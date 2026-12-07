# Run retrieval workloads and interpret comparisons

[Operator guide](Home) / [Benchmarks](Benchmarks)

## Run retrieval workloads and interpret comparisons

The UI defaults to the unchanged **Standard** workload suite. **Retrieval** is a separate,
user-selected mode that generates deterministic synthetic archives with a selected corpus style,
seed, approximate 256–32,768-token target derived from character counts, needle position, and
repetition count. It uses a server-enforced 1 MiB serialized request-body ceiling; output-token and
duration budgets still apply. The current proxy has no safe configured tokenizer preflight route, so
the displayed target is approximate and neither actual prompt token count nor context fit is known.
Run details show backend-returned cached-token and engine timing evidence when available and display
missing observations as unknown. Retrieval comparisons reject different workload/settings/cache
evidence rather than presenting mismatched pairs as comparable. Prompts, generated archives, needles,
answers, and response bodies are not persisted.

For direct API clients, send `"workload_mode": "retrieval"` with
`prompt_target_tokens` (256–32,768), `needle_position` (0–1), `corpus_style`
(`repetitive`, `technical`, `code`, or `mixed`), and integer `seed` (0–999,999,999).
Omitting `workload_mode` selects standard mode; retrieval-only fields are rejected in standard mode.

Comparisons keep correctness separate from performance and report repeated-run variation,
incomplete/truncated outcomes, and requested-setting confounders. Proxy timing is retrieved by the
exact returned proxy request ID after each inference request. Model-level aggregate draft acceptance
and approximate shared-device memory are contextual snapshots, not per-request attribution;
per-round acceptance,
active inference state, and applied runtime sampling/draft configuration are unsupported or unknown.
These synthetic checks are regression evidence for the tested behavior, not a general model-quality
score or proof that a configuration is faster.
