# llama-catalog-proxy

One OpenAI-compatible base URL for several independent inference backends. `llama-catalog-proxy`
combines their model catalogs and routes requests by model ID. Source:
[JakeRoxs/llama-catalog-proxy](https://github.com/JakeRoxs/llama-catalog-proxy).

This wiki contains the operator guide and the [contributor guide](Contributors). The contributor
guide covers development checks, pull requests, and container image publishing.

## Operator guide

For installation and basic routing, start with the [README](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/README.md#getting-started). You don't need to enable any optional features to run the proxy.

## Check a running proxy

These examples use the default host port from the Compose setup:

```sh
curl -fsS http://127.0.0.1:9292/health
curl -sS -i http://127.0.0.1:9292/ready
curl -fsS http://127.0.0.1:9292/v1/models
```

- **Is the proxy up?** `/health` checks the proxy without contacting backends.
- **Can it reach the backends?** `/ready` returns `503` if the default backend fails its probe. Optional backend failures appear in the response without failing readiness. Readiness doesn't mean a model is loaded.
- **Which model ID should I send?** Copy the public ID from `/v1/models`, including any backend prefix. If a request fails, use its proxy-generated request ID to find the matching [request log](Diagnostics#request-logs).

<a name="contents"></a>

## Find the procedure you need

| I want to…                                                                                                                                                                                                                                                                                                                                        | Go to                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <a name="configuration"></a><a name="configuration-reference"></a><a name="configuration-hot-reload"></a>Change routes, backend URLs, or timeouts                                                                                                                                                                                                 | [Configuration example and environment overrides](Configuration) · [Hot reload and restart rules](Configuration#configuration-hot-reload)                                                                                                                                                  |
| <a name="diagnostics-and-observability"></a><a name="protected-diagnostics-query-api"></a><a name="on-demand-diagnostics"></a><a name="agent-facing-mcp-diagnostics"></a><a name="request-logs"></a>Investigate failures or latency                                                                                                               | [Request logs](Diagnostics#request-logs) · [Timing and history](Diagnostics#diagnostics-and-observability) · [Protected API](Diagnostics#protected-diagnostics-query-api) · [One-shot report](Diagnostics#on-demand-diagnostics) · [MCP adapter](Diagnostics#agent-facing-mcp-diagnostics) |
| <a name="experimental-local-configuration-read-and-preview"></a><a name="experimental-durable-proposals"></a><a name="experimental-new-entry-review"></a><a name="experimental-backup-recovery"></a><a name="experimental-reviewed-apply-and-rollback"></a><a name="experimental-administrator-web-ui"></a>Review, apply, or undo a model setting | [Preview and proposals](Management) · [Apply and rollback](Management#experimental-reviewed-apply-and-rollback) · [Administrator UI](Management#experimental-administrator-web-ui)                                                                                                         |
| <a name="experimental-local-gguf-downloads"></a><a name="administrator-panel-ingestion-and-registration"></a>Download, adopt, or register a GGUF                                                                                                                                                                                                  | [Ingestion](GGUF-Ingestion) · [Interrupted-job recovery](GGUF-Ingestion#check-job-results-and-recover) · [Administrator panel](GGUF-Ingestion#administrator-panel-ingestion-and-registration)                                                                                              |
| <a name="controlled-synthetic-benchmark-runs"></a><a name="experimental-benchmark-web-ui"></a><a name="experimental-ab-variant-workflows"></a>Compare synthetic runs or review an A/B variant                                                                                                                                                     | [Benchmark CLI and web UI](Benchmarks) · [A/B variant workflow](Benchmarks#experimental-ab-variant-workflows)                                                                                                                                                                              |
| <a name="experimental-peer-federation"></a><a name="optional-operator-ca-mutual-tls-identity"></a><a name="local-audit-evidence"></a><a name="federation-backup-and-recovery"></a><a name="certificate-renewal"></a>Connect peers, grant access, or renew certificates                                                                            | [Peer federation](Federation) · [Backup and recovery](Federation#federation-backup-and-recovery) · [Certificate renewal](Federation#certificate-renewal)                                                                                                                                   |
| <a name="ollama"></a><a name="ollama-catalog-enrichment"></a>Connect Ollama or enrich its catalog                                                                                                                                                                                                                                                 | [Ollama setup](Ollama)                                                                                                                                                                                                                                                                     |
| <a name="comfyui-integration"></a>Route ComfyUI or coordinate shared GPU use                                                                                                                                                                                                                                                                      | [ComfyUI routing and GPU admission](ComfyUI)                                                                                                                                                                                                                                               |
| <a name="container-image-publishing"></a>Publish a container image                                                                                                                                                                                                                                                                                | [Container image publishing](Contributors#container-image-publishing)                                                                                                                                                                                                                   |

## Before making changes

- Keep the client listener on loopback or a trusted network. Use [HTTPS and access controls](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/README.md#configuration) before exposing it to untrusted clients, and keep each feature's credentials separate.
- Use a [preview and reviewed proposal](Management) before changing a model's configuration. A file write does not prove the backend applied the setting.
- Benchmark runs send real inference and can interfere with other users. After an uncertain write or interrupted job, inspect the relevant status and recovery procedure before retrying.
