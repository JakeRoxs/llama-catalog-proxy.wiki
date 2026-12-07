# Look up routing, freshness, and request limits

[Operator guide](Home) / [Federation](Federation)

## Peer routing and request limits

Readiness evidence is limited to the last completed local `/ready` health check for each explicitly
owned backend. Peer reports do not trigger probes. Before a check the status is `unknown`; canceled
checks do not replace the last completed observation. Results include their actual observation time
and source freshness, using `models_cache_ttl` as the freshness window. A ready health endpoint
does not prove a specific model is loaded or inference will succeed. Omitted readiness evidence
means it was not supplied, not that the backend is healthy.
The default `models_cache_ttl` is five minutes. For peer-published models, the owner applies this
TTL to the catalog observation and includes its absolute `expires_at` in each report. The owner
refreshes explicitly owned backend catalogs in the background before that TTL expires; this does
not depend on frontend `/v1/models` traffic. A receiver requires both a fresh peer report and
unexpired owner evidence. Report freshness is a separate 30-second connectivity check and does not
reset or extend the owner catalog's expiration. Failed owner catalog refreshes never extend it.

### Report polling and freshness

For outbound exchange, configure the peer's HTTPS origin and its separately issued token. The optional
`ca_file` replaces system trust with the specified PEM trust roots; without it, system roots are
used. Peers are polled at most every 15 seconds with bounded concurrency, a five-second timeout, no
redirects, and report validation against the configured node ID. Polling runs more frequently when
needed to refresh catalogs configured with a shorter `models_cache_ttl`. A failed refresh preserves
the last report as stale for at most 15 minutes. A successful receipt is considered fresh for
30 seconds; receipt freshness does not prove that the underlying source observations are fresh or
extend their owner-provided expiration. Peer outages do not change local readiness.

### Public model IDs and routing eligibility

The public catalog includes peer models under `@peer/<node>/<backend>/<model>`, where backend and
local model ID are unpadded base64url encodings of their exact UTF-8 bytes. Identical names and
aliases on different owners/backends remain distinct. The `@peer/` namespace is reserved when the
peer listener is enabled at startup; conflicting local catalog IDs are omitted. Stale peer models
remain visible but cannot be routed. Routing also requires a fresh receipt, fresh source
observation, matching owner incarnation/configuration, and the explicit inference grants. A stale,
missing, malformed, or disabled peer never falls back to the default backend. Source clocks must be
sufficiently synchronized; future timestamps are treated as unknown for routing.

### Accepted requests and forwarded headers

Peer inference supports JSON and multipart requests on the proxy's known inference POST paths,
without query parameters. Incoming client authorization and arbitrary headers are not sent to the
peer; the owner applies its own backend credentials. `X-Forwarded-For` and `X-Real-IP` are preserved
for llama-swap's activity `Source/Caller` and in-flight `Address` attribution. When neither address
header is provided, the requesting proxy supplies the connection address as `X-Forwarded-For`.
Forwarded addresses are informational and may be inaccurate; they do not identify or authorize a
caller. Multipart part headers other than
`Content-Disposition` and `Content-Type` are stripped for peer traffic. When peer routing is
enabled, multipart inference bodies are buffered for model inspection and limited by
`max_json_request_body_bytes`; local multipart requests within that limit remain unchanged.
Encoded or unsupported inference content types are rejected, and malformed JSON inference requests
return an error rather than falling back.

### Inspect peer reports

With `diagnostics_api_key` configured, `GET /diagnostics/v1/peers` lists peer receipt statuses;
`?node_id=node-b` includes that peer's bounded report and source evidence. These endpoints use the
existing diagnostics bearer token, not a peer token. Reloading configuration clears peer snapshots,
then starts new refreshes; removed peers disappear immediately.
