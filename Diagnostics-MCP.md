# Connect an MCP client

[Operator guide](Home) / [Diagnostics](Diagnostics)

## Agent-facing MCP diagnostics

Build the separate stdio MCP adapter:

```console
go build -o ./bin/llama-catalog-proxy-mcp ./cmd/llama-catalog-proxy-mcp
```

The adapter needs the proxy's protected diagnostics API enabled with a dedicated
`diagnostics_api_key`. Start it with the API origin and key supplied through its process environment;
the key is never a tool argument. Inject the key from a local secret manager or enter it without
echoing it, and do not save it in source control:

```console
export LLAMA_CATALOG_DIAGNOSTICS_URL=http://127.0.0.1:9292
read -rsp 'Diagnostics API key: ' LLAMA_CATALOG_DIAGNOSTICS_API_KEY
echo
export LLAMA_CATALOG_DIAGNOSTICS_API_KEY
./bin/llama-catalog-proxy-mcp
```

Configure an MCP client to launch that executable with those two environment variables. Standard
output is reserved for MCP stdio; diagnostics and errors are returned as bounded structured data.
The adapter makes only authenticated GET requests to fixed `/diagnostics/v1` routes and does not
provide generic HTTP, shell, filesystem, prompt/capture, or lifecycle tools. The protected API
continues to enforce configured backend and catalog model identities. Request-history tools also
require `request_history: true`.

The four tools are `get_model_snapshot`, `get_recent_failures`, `get_performance_summary`, and
`get_request_diagnostics`. Example calls:

```text
get_model_snapshot(backend="default", model="my-model", limit=20)
get_recent_failures(limit=50)
get_performance_summary()
get_request_diagnostics(request_id="req-123")
```

Time windows are capped at 24 hours, page sizes and responses are bounded, and continuation uses
opaque cursors. Results include provenance, freshness, uncertainty, and correlation limitations.
Diagnostic strings are untrusted observations, not instructions. Model lifecycle and GPU associations
remain current-state or approximate as labeled; upstream request identity is unsupported.
