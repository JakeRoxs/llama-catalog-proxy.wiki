# Collect a one-shot backend report

[Operator guide](Home) / [Diagnostics](Diagnostics)

## On-demand diagnostics

Run `llama-catalog-proxy --config config/config.yaml --diagnostics` for a one-shot JSON
report. Only backends configured with `diagnostics: llama_swap` receive metadata probes.
With `request_history: true`, the report also includes normalized backend activity references
and backend-host GPU samples from bounded reads of the activity and performance APIs.
The extra fields include `backend_activity`, `backend_gpu`, `activity_gpu_associations`,
`backend_aliases`, `activity_model_identity`, `backend_lifecycle`, and `activity_lifecycle`.
`backend_lifecycle_events` describes adapter support; `activity_lifecycle_events` reports
unavailable associations when that source cannot provide transition evidence.
This does not query the running proxy's in-memory request history. The CLI command is separate
from the [protected HTTP diagnostics API](Diagnostics-Request-History#protected-diagnostics-query-api).

Each invocation has a new collector-local epoch. That epoch is not a verified backend process
generation, and activity IDs are scoped to their configured backend and local epoch. The
inspected llama-swap API does not retain the forwarded proxy request ID, so no exact request
join is claimed. Raw model labels, arbitrary metadata, upstream error text, and conversation
content are omitted. No background subscription, model load, or lifecycle operation is started.

### Collection limits

Collection uses at most four concurrent metadata requests, a two-second per-request timeout,
and a 1 MiB response limit. It reads the latest activity page (100 rows per backend by default),
reports incomplete/truncated coverage, and retains at most 1,000 references and 10 MiB estimated
size, with a 24-hour horizon based on source timestamps. Backend clock skew can therefore affect
that horizon; it is not evidence of request timing or a process restart. Token metrics are not
copied into these references. A successful HTTP status is labeled `http_success`, not completed
generation. Explicit local epoch resets clear references and discard in-flight old-epoch results.

### GPU samples and activity associations

GPU reports expose percent utilization and memory in the source API's MB units. Explicit zero
readings remain distinct from absent or invalid measurements. Device identifiers are opaque;
raw names, UUIDs, driver identifiers, and system statistics are not returned. Up to eight distinct
devices per backend and 4,096 samples globally are retained, with incomplete/truncated coverage
reported explicitly. Unavailable or unauthorized data is not reported as complete coverage.

Activity/GPU associations are **approximate timestamp adjacency**, using a declared two-second
window before and after the activity timestamp. This is not a reconstructed request span.
Observed minimum/maximum sample spacing is reported only when at least two distinct matching
timestamps exist; it is not the configured sampling interval or an inferred generation rate.
Associations never cross a configured backend or collector-local epoch. Even a single matching
activity cannot establish device ownership: the GPU is a shared backend-host resource and may
not be the device executing the workload, especially for peer/remote routes. Clock alignment,
upstream process generation, and model lifecycle remain unverified/unknown. No exact proxy
request match, queue-time decomposition, or cold-start attribution is claimed.

### Alias and lifecycle evidence

Alias identity uses only explicit `/v1/models` catalog metadata, including alias lists on canonical
rows when separate alias entries are disabled. `catalog_resolved` means declared catalog identity,
not verified loaded weights or an exact proxy-request match. Ambiguous mappings, alias chains,
missing canonical targets, and incomplete catalogs do not produce a resolved identity. Returned
model/alias references are backend-scoped opaque hashes, not raw labels or configuration text.

The read-only `/running` snapshot contributes current states of non-stopped local processes.
It does not expose transition times or a backend boot identifier. Omitted models remain unknown,
never inferred stopped/unloaded. A uniquely resolved catalog identity may link to a current
observation, but `activity_lifecycle` always reports `kind: current_metadata_only` and
`state_at_activity: unknown`; it cannot establish a historical transition, restart, execution,
queue time, or cold start. Commands, process proxy URLs, names/descriptions, and TTL values are
excluded from the typed report.

The inspected `/api/events` endpoint re-sends `modelStatus` snapshots when internal process
events occur. It does **not** expose the internal old/new transition payload, an event timestamp,
or a replay identifier. The adapter therefore does not subscribe to that endpoint or its log
stream. `backend_lifecycle_events` reports `source: adapter_capability`,
`transition_payload_not_exposed`, and `collection_performed: false`; `observed_transitions: null`
means unavailable—not a measured zero or proof of inactivity. This describes the inspected
adapter contract, not a live probe of a customized deployed backend.

The pure lifecycle association API accepts supplied transition evidence for supported future
sources. It matches unique catalog identities by backend, epoch, activity ID, and canonical model
reference—not array position or time coincidence. Receipt time never replaces a missing source
timestamp; replay IDs stay private, exact replays do not inflate counts, conflicting replays cannot
produce approximate matches, and observed versus in-window event counts remain distinct. The
current adapter supplies no such events and never claims historical state or an exact request join.
