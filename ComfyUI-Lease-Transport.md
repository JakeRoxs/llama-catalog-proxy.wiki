# Look up the test-only lease transport

[Operator guide](Home) / [ComfyUI](ComfyUI)

## Look up the test-only lease transport

The separate Linux private Unix-socket transport is implemented and tested but is not started by the application
and has no configuration/CLI binding. It requires an existing owner-only directory, creates a
mode-`0600` socket, rejects symlink directories and existing paths, and never binds TCP or peer routes.
The version-1 protocol has GET `/v1/lease/status` and POST `acquire`, `activate`, `release`, and
`invalidate` under `/v1/lease/`. POSTs require `application/json` with `version: 1` and, except for
acquisition, a `lease_id`. Bodies are capped at 2 KiB, mutations at eight concurrent requests, and
operations at a caller-configured bounded timeout. The successful operation's `operation_lease_id`
binds its result/receipt; the separate `lease_id` reports the current snapshot, which may have advanced.

Transport startup and shutdown force `unknown`, discard receipts/lease IDs, preserve outstanding
in-process reservations, and cancel active verification. No startup `/free` or automatic recovery
occurs. POST `/v1/lease/reconcile` returns `501` until the owner binding can establish exclusive
admission; a client-supplied assertion is not sufficient. Unexpected existing sockets are not assumed
stale or removed. Cleanup removes only the same socket inode created by this transport.

This is not a deployment-level lock: it has no durable restart recovery, deployed helper endpoint,
or enforcement over direct llama-swap clients and autonomous loads. Do not treat these tests or the
standalone release CLI as proof of a safe shared-GPU handoff. `admission_backends` enables only the
documented best-effort gate over requests mediated by catalog-proxy; persistent-container lifecycle
management is not implemented.
