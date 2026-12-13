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

## Workload modes

All modes send live inference and require `--allow-active-inference-interference`.
The benchmark is serial and bounded; it does not load or unload models, tune
settings, or verify that a backend honored a requested setting. Missing
measurements remain unknown rather than being treated as zero.

### Standard

Standard mode is the default and uses the registered correctness workloads,
including the `tool_round_trip` workload. The optional `--tool-choice` flag
accepts only `auto`, `required`, or `none`:

```console
./bin/llama-catalog-proxy-benchmark run \
  --backend default --model your-public-model-id \
  --allow-active-inference-interference \
  --tool-choice required
```

When omitted, no `tool_choice` override is sent and the server default applies.
The setting applies only to the tool-enabled request in `tool_round_trip`.
Reports preserve this allowlisted value as request intent; the supported
diagnostics API does not establish whether the backend honored it. Standard-mode
comparisons reject runs with different `tool_choice` values.

### Retrieval

Retrieval mode builds a deterministic synthetic corpus and places a known
needle at a selected relative position. Specify a seed, corpus style
(`repetitive`, `technical`, `code`, or `mixed`), approximate target size, and
needle position from `0` to `1`:

```console
./bin/llama-catalog-proxy-benchmark run \
  --backend default --model your-public-model-id \
  --workload-mode retrieval \
  --seed 20261212 --corpus-style mixed \
  --prompt-target-tokens 8192 --needle-position 0.5 \
  --allow-active-inference-interference
```

Prompt size is an estimate derived from text length, not an exact tokenizer
count. The normal request, duration, and output-token limits still apply.

### Generation

Generation mode uses a fixed, versioned writing prompt to measure bounded
decode behavior. Text and reasoning are never persisted; correctness is
`not_evaluated`. Decode rate and first-output timing are used only when supplied
by the proxy; unavailable evidence remains unknown.

```console
./bin/llama-catalog-proxy-benchmark run \
  --backend default --model your-public-model-id \
  --workload-mode generation \
  --allow-active-inference-interference
```

### Stress generation

Stress mode is a separate, explicitly acknowledged profile—not a larger normal
generation run. It sends exactly 16 serial generation requests and requires
both `--allow-active-inference-interference` and `--allow-stress-workload`.
`--repetitions` is rejected in this mode. Per-request output is capped at 128
tokens; the normal maximum total output reservation (4,096 tokens), request
count (21), and duration (five minutes) ceilings remain in force. Stress runs
compare only with compatible stress runs.

```console
./bin/llama-catalog-proxy-benchmark run \
  --backend default --model your-public-model-id \
  --workload-mode stress \
  --allow-active-inference-interference \
  --allow-stress-workload
```

### Cache sequence

Cache-sequence mode sends the same fixed prompt three times serially and keeps
request-ordered proxy observations, including cached-token counts only if the
proxy reports them. It does not clear or prime a cache, prove cold or warm
state, or infer a cache hit from request order. `--cache-state` is an operator
declaration; use `unknown` when the state is not known.

```console
./bin/llama-catalog-proxy-benchmark run \
  --backend default --model your-public-model-id \
  --workload-mode cache-sequence \
  --allow-active-inference-interference
```

### Vision

Vision mode sends one deterministic 64×64 PNG fixture with red, green, blue,
and yellow quadrants and validates the returned color identification in memory.
The benchmark API does not expose reliable runtime vision-capability evidence,
so the operator must explicitly acknowledge that uncertainty with
`--allow-unknown-vision-capability`. The image, base64 payload, response, and
reasoning are not persisted. The fixture, request, response, and output-token
limits are bounded; the vision output limit is at most 32 tokens. Vision mode
does not support streaming or a repetition override.

```console
./bin/llama-catalog-proxy-benchmark run \
  --backend default --model your-public-model-id \
  --workload-mode vision \
  --allow-active-inference-interference \
  --allow-unknown-vision-capability
```
