# Configure the Linux ingestion API

[Operator guide](Home) / [GGUF Ingestion](GGUF-Ingestion)

## Experimental local GGUF downloads

On Linux, optionally add this section under `management` to enable the HTTPS ingestion API:

```yaml
  ingestion:
    directory: /models
    record_directory: /ingestion-records
    max_records: 100
    token: "<unique-random-ingestion-token-at-least-32-characters>"
    # huggingface_token: "<optional-distinct-hugging-face-read-token>"
    max_bytes: 107374182400
    max_directory_bytes: 1099511627776
    min_free_bytes: 107374182400
    timeout: 4h
    file_mode: "0640"
```

### Model directory and credentials

Mount an existing, proxy-user-owned model directory read-write. It must not be a symlink or
group/world writable, and must be separate from management targets/stores and benchmark reports,
including resolved symlink aliases. Exclude uncooperative writers while ingestion runs. The backend
needs directory traversal and file read access; choose `"0600"` or `"0640"` and configure ownership
and group access accordingly. Keep credentials in protected runtime configuration, separate from
other configured credentials, and never put them in URLs or request bodies.

### Download limits

- `max_bytes` limits each artifact.
- The required positive `max_directory_bytes` limits the sum of logical regular-file sizes in the
  model directory and its subdirectories, including hidden files and the staged download. Hard links
  are counted once per directory entry; symlinks are not followed. Nested filesystems, unreadable
  entries, excessive depth (over 64), or more than 100,000 entries cause the job to fail closed.
  Replacement must fit the old and staged files simultaneously. This is not a filesystem quota:
  metadata, allocated blocks,
  external hard links and outside writers are not controlled.
- The required positive `min_free_bytes` reserves filesystem space available to the proxy user,
  checked before and during staging and after synchronization.

Existing ingestion configurations must add both required settings before restart. Other processes
can consume space between checks. Neither setting deletes files or replaces filesystem quotas
and monitoring. Adoption is read-only and does not enforce these download limits.

### Record directory

Mount a separate existing persistent `record_directory` read-write. It must be owned by the proxy
user, private (mode `0700`), and separate from the model directory, management targets/stores, and
benchmark reports, including symlink aliases. Only one proxy process can own it at a time. The
filesystem must support atomic rename without replacement and file/directory synchronization.
`max_records` must be between 1 and 256.

## Download, adopt, or replace an artifact

Use the ingestion token as `Authorization: Bearer <token>` on the management HTTPS listener.
`POST /management/v1/ingestion/jobs` requires JSON, an explicit existing-file policy, and the
corresponding authorization. To download only when the destination does not exist:

```json
{"source":{"repository":"owner/repo","filename":"model.gguf","revision":"main"},"allow_download":true,"existing_file":"reject"}
```

Alternatively, `source` can supply a supported Hugging Face `url` and, when needed, `revision`.
Only single files and single-component revisions are supported; nested and split artifacts are
rejected. Branches and tags may change and are not resolved commit evidence. At most one job runs
at a time. Use `GET /management/v1/ingestion/jobs/current` or
`GET /management/v1/ingestion/jobs/{id}` for status, and an empty-body
`POST /management/v1/ingestion/jobs/{id}/cancel` to request cancellation. Browser origins, when
present, must match the HTTPS management origin; query strings are not accepted.

To adopt an existing file without downloading or changing it:

```json
{"source":{"filename":"model.gguf"},"existing_file":"adopt","allow_adoption":true,"acknowledge_unverified_source":true}
```

Adoption accepts only a safe, owned, single-link regular file in the configured directory. It
reads the entire file to calculate SHA-256, applies the per-file size and job timeout, and performs
bounded GGUF metadata inspection. Its record reports `source.kind: "local"`,
`publication: "existing"`, and `durability: "not_applicable"`; it does not assert that the file
came from Hugging Face or that its hash or integrity was verified. The file can then be used in the
reviewed new-entry workflow. Exclude uncooperative writers while it is inspected.

To explicitly replace an existing file with a downloaded artifact:

```json
{"source":{"repository":"owner/repo","filename":"model.gguf","revision":"main"},"allow_download":true,"existing_file":"replace","allow_replacement":true,"acknowledge_exclusive_window":true}
```

Replacement requires an existing safe, owned, single-link regular file. It stages and inspects a
complete new artifact, rechecks the old file, and atomically replaces it; it does **not** create a
backup of the old artifact. A running backend may retain the old inode or behave differently; the
proxy cannot establish whether the model is loaded or stop outside writers. The exclusive window
must exclude uncooperative writers for the entire job. Both old and staged files occupy disk
space until replacement. Missing destinations are not silently treated as new downloads.
