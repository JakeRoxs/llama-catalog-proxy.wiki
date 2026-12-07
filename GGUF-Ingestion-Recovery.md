# Check jobs and recover after an interruption

[Operator guide](Home) / [GGUF Ingestion](GGUF-Ingestion)

## Check job results and recover

While a job runs, its publication state is unknown; after completion, inspect `publication`,
`durability`, and `error_codes` before retrying, especially for unknown publication or cleanup
failure. `not_published` describes the job, not proof that no existing file is present. The
current-job endpoint retains only the latest job in memory. Durable records are available through
`GET /management/v1/ingestion/records` and `GET /management/v1/ingestion/records/{id}`; they
contain the requested source and inspection result at that time, not evidence that the file remains
unchanged or is configured or loaded.

An unfinished record becomes `interrupted` on restart with publication still `unknown`. A job with
an unknown publication, uncertain durability, failed cleanup, or an error after publication also
requires review. New jobs are blocked until each such record has been inspected and acknowledged:
send `POST /management/v1/ingestion/records/{id}/acknowledge` with JSON
`{"acknowledge_uncertain_outcome":true}`. Acknowledgment records operator review; it does not verify
the artifact or resolve the unknown outcome. Inspect the model directory and any private
`.ingest-*.partial` files manually before acknowledging or retrying. A record-write failure after
publication is reported separately and blocks new jobs; restart and inspect the recovered record
and filesystem before acknowledgment. A crash during a record write may leave a private
`.record-*.tmp` file; the record store refuses startup until an operator examines and resolves the
unexpected file. Do not blindly delete it or assume it proves publication.

At the configured limit, the oldest completed record that needs no review or has been acknowledged
is automatically removed when a new job starts. Unacknowledged records block new jobs and are never
evicted. Acknowledged interrupted records are not automatically removed; if they fill the store, an operator must manage retention
offline after stopping the proxy. The store never deletes model artifacts. Ingestion does not
automatically register, load, or run models.

Downloads use HTTPS and a conservative allowlist of Hugging Face redirect hosts, not proxy
environment variables or native Xet reconstruction. Unsupported hosts, redirects, encoded or
unknown-length responses fail explicitly. SHA-256 is calculated but **not verified** against
trusted upstream evidence; bounded GGUF metadata parsing does not prove complete tensor data,
integrity, or loadability. Enabling, disabling, or changing ingestion configuration, including its
credentials and limits, requires a restart; an ordinary configuration reload preserves the current
job.
