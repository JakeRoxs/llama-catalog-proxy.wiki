# Read and preview typed settings

[Operator guide](Home) / [Management](Management)

## Experimental local configuration read and preview

The default-off management listener is independent of federation and diagnostics. Configure a
separate HTTPS address, certificate, and randomly generated preview token in protected runtime
configuration:

```yaml
management:
  listen: "127.0.0.1:9294"
  tls_cert_file: /config/management-cert.pem
  tls_key_file: /config/management-key.pem
  preview_token: "<unique-random-token-at-least-32-characters>"
  targets:
    local:
      directory: /llama-swap-config
      filename: config.yaml
```

For read-only use, mount the llama-swap configuration **directory** read-only at the configured path;
the proxy process needs read permission. File access is currently supported only on Linux. Target IDs are configured
aliases, not client-supplied paths; filenames cannot be paths or symlinks. Use a token distinct from
diagnostics, peer, and configured backend credentials, and use a certificate trusted by clients.
Protect access to the listener and never send the token over plaintext.

Both endpoints use `Authorization: Bearer <token>` and `Content-Type: application/json`. To read
explicitly configured settings, send `POST /management/v1/settings`:

```json
{"target_id":"local","model_id":"example"}
```

The response contains the target and model IDs, the source SHA-256 revision, and a `settings`
object with only flags explicitly present in the command. Numbers and booleans are JSON values;
absent settings are omitted, not inferred from defaults. These are configuration values, not
evidence of effective runtime settings.

To preview changes, send `POST /management/v1/preview`:

```json
{"target_id":"local","model_id":"example","settings":{"context_size":4096,"fit":true}}
```

Supported typed settings are `context_size`, `fit`, `fit_context`, `fit_target`, `cache_ram`,
`batch`, `ubatch`, `parallel`, `flash_attn`, `cache_type_k`, `cache_type_v`, and `gpu_offload`.
The catalog validates batch/ubatch to 1..4096 (a catalog policy bound, not an upstream guarantee),
parallel to -1 (auto) or a positive value, and GPU offload to `auto`, `all`, or an integer at least
-1. Flash attention accepts `on`, `off`, or `auto`; KV cache types accept `f32`, `f16`, `bf16`,
`q8_0`, `q4_0`, `q4_1`, `iq4_nl`, `q5_0`, or `q5_1`. Symbolic GPU values remain symbolic.

Each requested flag must already exist in a recognized, single-line direct `llama-server` command;
block scalars, unknown arguments, shell syntax, and other ambiguous forms are rejected. A matching
per-model `LLAMA_ARG_*` environment override rejects the edit rather than guessing precedence;
unrelated environment entries are preserved. Values sourced from macros are not directly editable.
The response contains only target/model IDs, a SHA-256 source revision, before/after setting values,
and `validation: "yaml_syntax_and_supported_command_only"`. It does not expose the configuration or
command, execute llama-swap validation, verify runtime settings, save a proposal, or write a file.
Neither endpoint replaces the file. These are requested configuration values, not evidence of
effective runtime settings. Absolute GGUF model paths may be single-quoted when they use supported
path characters.

## Experimental durable proposals

Proposal storage is separately opt-in and does not permit configuration writes. Add this to the
`management` section to enable it:

```yaml
proposal_store:
  directory: /proposal-state
  token: "<unique-proposal-token-at-least-32-characters>"
```

Mount a dedicated persistent directory at that path. It must already exist, be owned by the proxy's
effective user, have no group or world permissions (for example `0700`), and be separate from all
configured target and backup directories. This feature currently supports Linux only. The store must not be
modified by unrelated processes; its advisory locking coordinates only cooperating proxy instances.
The proposal token must differ from the preview, diagnostics, peer, and backend credentials. The
preview credential cannot create, list, or delete proposals, and the proposal credential does not
grant access to the settings or preview endpoints.

Using the proposal token, `POST /management/v1/proposals` accepts the same target, model, and
settings as preview plus its `revision`:

```json
{"target_id":"local","model_id":"example","revision":"<preview-revision>","settings":{"context_size":4096}}
```

The source observed during creation must match that revision or the request returns 409. The saved record binds
the target alias and configured directory/filename fingerprint, model, requested settings, source
revision, and redacted changes; it contains no source or candidate configuration. `GET
/management/v1/proposals` lists IDs, `GET /management/v1/proposals/{id}` retrieves one, and `DELETE
/management/v1/proposals/{id}` explicitly deletes it. Proposals remain across restarts until deleted.
The store holds at most 256 records; when full, it rejects new proposals rather than evicting any.
Store errors are reported explicitly; after a failed or interrupted write, list records before
retrying because the outcome may be uncertain. A malformed record can be deleted by its listed ID.

A saved proposal is not permission to apply or proof of effective runtime settings.
`POST /management/v1/proposals/{id}/verify` (with the proposal
token and no request body) rechecks its configured target, source revision, and reviewed changes.
It returns `status: "matched_when_checked"` or 409 when the target, revision, or review no longer
matches. This is a point-in-time check, not an apply authorization or guarantee: external writers
are not locked and may change the source immediately afterward.

Proposal creation, retrieval, deletion, and verification never replace the target file.
