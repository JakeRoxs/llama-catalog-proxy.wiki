# Run and compare benchmarks from the CLI

[Operator guide](Home) / [Benchmarks](Benchmarks)

## Controlled synthetic benchmark runs

Build the separate benchmark command:

```console
go build -o ./bin/llama-catalog-proxy-benchmark ./cmd/llama-catalog-proxy-benchmark
```

The runner sends inference requests, so every run requires the explicit
`--allow-active-inference-interference` opt-in. The proxy API does not expose active inference state;
use the flag only when you accept possible interference with other users. The runner never loads or
unloads models, restarts services, changes configuration, or tunes settings. It accepts only a
loopback/private-network IP endpoint, does not follow redirects, runs at concurrency 1, and requires
the requested model to be uniquely observed ready with lifecycle evidence no older than five minutes.
Configure the protected diagnostics API and request history first. Enable both
`request_history: true` and
`request_observation: true` to collect proxy timing observations; missing observations remain
unknown. Supply the dedicated diagnostics key through the environment, not a command-line argument:

```console
export LLAMA_CATALOG_DIAGNOSTICS_URL=http://127.0.0.1:9292
read -rsp 'Diagnostics API key: ' LLAMA_CATALOG_DIAGNOSTICS_API_KEY
echo
export LLAMA_CATALOG_DIAGNOSTICS_API_KEY
./bin/llama-catalog-proxy-benchmark run \
  --backend default \
  --model your-public-model-id \
  --repetitions 2 \
  --time-budget 4m \
  --token-budget 4096 \
  --cache-state unknown \
  --allow-active-inference-interference
```

Each run uses versioned synthetic fixtures for a tool round trip, low/high reasoning controls,
literal `</think>` text, system-prompt defaults, and fenced examples. Limits are three repetitions,
128 output tokens per request, 4,096 reserved output tokens, and five minutes; cancellation saves
a partial report. Reports and comparisons are written under the Git-ignored `benchmark-runs/`
directory with owner-only permissions. They store settings, byte counts, request IDs, bounded
measurements, and correctness outcomes, never request/response bodies or reasoning text.
Comparisons of partial or canceled runs include per-workload recorded and expected sample counts;
missing workloads and observations remain unmeasured rather than being treated as successes.

Compare two saved run IDs with:

```console
./bin/llama-catalog-proxy-benchmark compare \
  --baseline 'bench-<baseline-id>' \
  --candidate 'bench-<candidate-id>'
```
