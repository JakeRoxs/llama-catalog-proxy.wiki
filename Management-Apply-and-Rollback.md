# Apply or roll back reviewed changes

[Operator guide](Home) / [Management](Management)

## Experimental reviewed apply and rollback

Writes are disabled unless the [proposal store](Management-Preview#experimental-durable-proposals),
[backup store](Management-Backups), and a fourth, distinct credential are configured in `management`:

```yaml
write_token: "<unique-write-token-at-least-32-characters>"
```

The write token must differ from the preview, proposal, backup, diagnostics, peer, and backend
credentials. It authorizes apply and rollback, but not proposal or backup management. Grant it only
to trusted operators. Mount the target **directory** read-write for managed writes; a read-only
mount continues to prevent them. Proposal and backup stores must remain private, persistent, and
separate from each other and all targets. The proxy does not start, stop, or reload a model itself.
However, replacing a configuration watched by llama-swap can reload it and stop running models,
interrupting inference.

### Send an apply or rollback request

Review the proposal before using the write token to send
`POST /management/v1/proposals/{id}/apply`. Review backup metadata before using
`POST /management/v1/backups/{id}/rollback`. Each request requires `Content-Type: application/json`
and all three explicit acknowledgements:

```json
{"acknowledge_review":true,"acknowledge_disruption":true,"acknowledge_exclusive_window":true}
```

The exclusive edit window means other writers must be paused or take the same exclusive advisory
`flock` on the target directory through replacement. The proxy cannot enforce this for
uncooperative writers. Acknowledgements are operator assertions, not proof that review or exclusion
occurred. Apply rechecks the saved proposal, target binding, current source revision and reviewed
changes while holding the relevant locks. Rollback requires the current content to match the
backup's recorded written revision. No-op and stale operations are rejected.

### Backups and file replacement

Before each replacement the proxy durably saves the current content in the protected backup store.
It stages and atomically renames a same-directory file, preserving the target's owner, group, mode,
and accessible extended attributes where supported. Symlinks, hard links, special permission bits,
unsafe metadata, and unsafe stores are rejected. Attribute visibility and writability depend on the
filesystem and OS. After a durable replacement, the oldest backup is rotated if the configured limit
was reached. Rollback also creates a backup of the version it replaces; this can permit a later
reverse rollback while its revision precondition holds.

### Read the result

Successful requests return `status: "written"`, `durability: "confirmed"`, a `backup_id` and
`candidate_revision`. They report `observed: "unknown"` and `effective: "unknown"`: local YAML and
supported-command checks are not llama-swap validation or proof that settings became effective.
A 409 indicates a stale, mismatched, or unchanged request. Other failures may return a JSON result
with `status: "not_written"`, `"written"`, or `"unknown"` and an error code. A known replacement
with uncertain directory sync reports `"written"` and `"uncertain"` durability. A rename error
reports `"unknown"` because some filesystems cannot prove whether it took effect. Backup rotation
can fail after a confirmed write; this returns an error rather than claiming the operation fully
succeeded. Backups are retained on uncertain outcomes, possibly exceeding the limit and requiring
explicit recovery before another write.

### llama-swap configuration-watch test

In an isolated test of llama-swap revision `85cbb9b`, a running fake model retained its original
startup argument after an apply with config watching disabled. With `-watch-config` enabled, apply
and rollback stopped the running fake process; a subsequent model request started a new process
with the updated argument. The model remained visible in the catalog while no process was running.
This does not verify actual llama-server settings or guarantee reload on other versions or filesystems.
That revision's optional watcher polls file modification time and size, so a write alone does not
guarantee that a change is detected.

The opt-in integration test requires Linux, Go, `unshare`, `ip`, permission to create user and
network namespaces, and a clean local llama-swap binary built from revision
`85cbb9b59ba71d7cbd5c73b3a9e345118f0cb217`. It starts the reference binary and a fake model only
inside a private network namespace:

```sh
LLAMA_SWAP_TEST_BINARY=/absolute/path/to/llama-swap go test ./internal/proxy -run '^TestLlamaSwapReloadWithManagedWrite$' -count=1
```

### Recover from an interrupted write

Do not blindly retry after an error, timeout, lost response, or process interruption: inspect the
target revision and backup metadata in the protected environment first. `backup_id` on an error
identifies an attempted backup whose existence or durability may itself be uncertain. A failed
temporary-file cleanup requires inspecting the target directory; a temporary file can contain
sensitive configuration. The API does not provide exactly-once execution or prove that llama-swap
accepted or loaded the written file.

### Reload and restart rules

Starting or changing the listener address requires a restart. Target policy, token, and TLS files
reload with the proxy configuration; removing `management` disables access unless ingestion is
enabled, in which case a restart is required. An invalid reload keeps the previous policy. The client
listener reserves `/management` when management was enabled at startup; the diagnostics API remains
read-only.
