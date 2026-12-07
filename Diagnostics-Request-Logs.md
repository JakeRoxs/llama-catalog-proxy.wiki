# Find a request in proxy logs

[Operator guide](Home) / [Diagnostics](Diagnostics)

## Request logs

Structured request logs include a proxy-generated request ID, method, path, route kind,
selected backend ID, status, duration, and response size. The request ID is echoed back to the
client and forwarded upstream so request and error events correlate. Incoming request IDs are never
trusted or logged verbatim. Log fields omit query strings, model IDs, request bodies, and configured
credentials/secrets.
