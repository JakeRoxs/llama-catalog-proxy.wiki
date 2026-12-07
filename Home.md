# llama-catalog-proxy

One OpenAI-compatible base URL for several independent inference backends. `llama-catalog-proxy`
combines their model catalogs and routes requests by model ID. Source:
[JakeRoxs/llama-catalog-proxy](https://github.com/JakeRoxs/llama-catalog-proxy).

## Operator guide

Start with the [README quickstart](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/README.md#getting-started) for installation and basic routing. All features below are optional.

## Check a running proxy

These examples use the default host port from the Compose setup:

```sh
curl -fsS http://127.0.0.1:9292/health
curl -sS -i http://127.0.0.1:9292/ready
curl -fsS http://127.0.0.1:9292/v1/models
```

- **Is the proxy up?** `/health` checks the proxy without contacting backends.
- **Can it reach the backends?** `/ready` returns `503` if the default backend fails its probe. Optional backend failures appear in the response without failing readiness. Readiness doesn't mean a model is loaded.
- **Which model ID should I send?** Copy the public ID from `/v1/models`, including any backend prefix. If a request fails, use its proxy-generated request ID to find the matching [request log](Diagnostics-Request-Logs#request-logs).

<a name="contents"></a>

## Find the procedure you need

- <a name="configuration"></a><a name="configuration-reference"></a><a name="configuration-hot-reload"></a>[Configure the proxy](Configuration)
- <a name="diagnostics-and-observability"></a><a name="protected-diagnostics-query-api"></a><a name="on-demand-diagnostics"></a><a name="agent-facing-mcp-diagnostics"></a><a name="request-logs"></a>[Investigate errors or latency](Diagnostics)
- <a name="experimental-local-configuration-read-and-preview"></a><a name="experimental-durable-proposals"></a><a name="experimental-new-entry-review"></a><a name="experimental-backup-recovery"></a><a name="experimental-reviewed-apply-and-rollback"></a><a name="experimental-administrator-web-ui"></a>[Manage model settings or administrator access](Management)
- <a name="experimental-local-gguf-downloads"></a><a name="administrator-panel-ingestion-and-registration"></a>[Download, adopt, or register a GGUF](GGUF-Ingestion)
- <a name="controlled-synthetic-benchmark-runs"></a><a name="experimental-benchmark-web-ui"></a><a name="experimental-ab-variant-workflows"></a>[Benchmark models or compare A/B variants](Benchmarks)
- <a name="experimental-peer-federation"></a><a name="optional-operator-ca-mutual-tls-identity"></a><a name="local-audit-evidence"></a><a name="federation-backup-and-recovery"></a><a name="certificate-renewal"></a>[Connect peers, grant access, or renew certificates](Federation)
- <a name="ollama"></a><a name="ollama-catalog-enrichment"></a>[Connect Ollama or enrich its catalog](Ollama)
- <a name="comfyui-integration"></a>[Route ComfyUI or coordinate GPU sharing](ComfyUI)
- <a name="container-image-publishing"></a>[Contribute or publish a container image](Contributors)

## Before making changes

- Keep the client listener on loopback or a trusted network. Use [HTTPS and access controls](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/README.md#configuration) before exposing it to untrusted clients, and keep each feature's credentials separate.
- Use a [preview and reviewed proposal](Management) before changing a model's configuration. A file write does not prove the backend applied the setting.
- Benchmark runs send real inference and can interfere with other users. After an uncertain write or interrupted job, inspect the relevant status and recovery procedure before retrying.
