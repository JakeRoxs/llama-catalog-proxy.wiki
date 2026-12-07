# Enable timing observations and request history

[Operator guide](Home) / [Diagnostics](Diagnostics)

## Diagnostics and observability

`request_observation: true` independently opts in to bounded metadata observation for POST
`/v1/chat/completions` and `/v1/completions`; it is **off by default** and does not enable history.
It adds a `request_observation` summary log keyed by generated request ID and configured backend,
not raw model labels, request/response text, headers, or error strings. No usage options or client
generation settings are added. Configuration reload can toggle observation.

Summaries distinguish real upstream-header latency, the first successful body write, first
recognized streamed output (including reasoning/tools), first answer text, and total handler time.
These are proxy observations, not engine token timestamps or proof of delivery over the client
socket. Non-streamed JSON does not establish streaming output times. Reported usage/cache/reasoning
counts retain missing-versus-zero values; supported llama-server timing fields are separate from
proxy wall times. No token counts or throughput are invented.

Inspection supports uncompressed OpenAI-style chat/completion SSE and JSON. Upgrades, compressed
responses, status errors, and unknown content types remain uninspected. Framing/JSON buffers are
limited to 64 KiB; malformed/oversized metadata is ignored without changing forwarded bytes and
marks inspection partial. SSE completion requires `[DONE]` and clean transport; a choice-level
finish reason alone is not whole-stream completion. Length limits, incomplete streams, cancellation,
transport failure, and aborts remain distinct. Summaries release transient body buffers at finish
and never close the underlying response writer. Observation has CPU/allocation cost even though
forwarding stays streaming; keep it disabled when that metadata is not needed.

`request_history: true` opts in to bounded, in-memory proxy request history; it is disabled
by default. Retention defaults are 1,000 records, 24 hours, and 10 MiB of estimated retained
record size, with the oldest records evicted first. Records contain proxy-generated request IDs,
configured backend IDs, HTTP/transport outcomes, and wall-clock timing, not request bodies,
response text, URL paths or queries, credentials, or arbitrary client model labels. A successful
HTTP response does not establish that an inference generation completed. History is local to the
current configuration handler:
configuration reloads and proxy restarts start a new, empty history. This setting does not
enable the protected API by itself or start background polling of backend activity logs. The
protected query surface also requires the dedicated `diagnostics_api_key` below.
The inspected llama-swap activity API does not retain `X-Request-ID`, so forwarding that header
alone cannot establish an exact upstream activity match.

When **both** `request_history` and `request_observation` are enabled, eligible request records
also retain a sanitized `proxy_observation` projection. Observation alone produces its summary
log without a history store; history alone retains the existing HTTP/transport record without
response inspection. The projection separates proxy wall phases from upstream-reported usage
and engine timing, preserves unknown versus zero, and cannot create an upstream activity or model
identity. It follows the same retention limits, reload lifetime, and frozen-page copy rules as
the enclosing proxy record, with a separate fixed 4 KiB per-projection budget. Invalid or unfinished
summaries are rejected; uninspected bodies cannot supply usage or output-phase evidence. A timing
attachment is not an upstream request-ID or lifecycle join.

The internal `QueryPage` API freezes filtered history for mutation-stable pagination. Cursors are
authenticated and bound to their store, filter, and page size. Snapshot storage has a separate
budget of 100 snapshots and 10 MiB estimated size, at most 1,000 records per snapshot, and a
five-minute lifetime. Expired or capacity-evicted cursors return an error rather than silently
switching to live history. The legacy offset-based `Query` API does not offer this guarantee.

## Protected diagnostics query API

The HTTP query API is disabled when `diagnostics_api_key` is empty. Configure a dedicated random
bearer secret in the protected runtime config file; it is separate from all backend inference keys.
Do not place credentials in query strings. Both the legacy `/diagnostics` route and `/diagnostics/v1/`
namespace require `Authorization: Bearer <key>`; unauthenticated/disabled access returns 401/404.
Responses set `Cache-Control: no-store`.

Read-only GET routes include:

- `/diagnostics` or `/diagnostics/v1/backends` — backend capability snapshots.
- `/diagnostics/v1/models?backend=&model=&status=&limit=&cursor=` — typed per-model snapshots with
  authenticated stable cursors bound to filters/page size and short-lived frozen pages.
- `/diagnostics/v1/requests?since=&until=&backend=&status=&requestid=&limit=&cursor=` and
  `/diagnostics/v1/requests/{request_id}` — proxy-local request history when `request_history: true`.
  Request model filtering returns explicit `model_attribution_unsupported`; no join is inferred from
  overlapping model names or timestamps.
- `/diagnostics/v1/summary?since=&until=&backend=&status=` — bounded transport/generation outcome
  counts and duration statistics with explicit sample denominators.

Time queries are limited to 24 hours. Pagination is bounded; expired/evicted cursors fail explicitly
rather than falling back to live data. Diagnostics collection runs only in response to an authorized
query, with bounded worker concurrency, request rate, per-source timeouts, rows and body sizes. No
inference, model-load, swap, restart, reconfigure, logs, or arbitrary upstream paths are exposed.
Unknown, unavailable, stale, ambiguous and unsupported data is not silently reported as a successful
empty result.
