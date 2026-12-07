# Review a new model entry

[Operator guide](Home) / [Management](Management)

## Experimental new-entry review

With Linux ingestion and a proposal store configured, use the **preview token** to send
`POST /management/v1/creation/preview` with a successful, durable ingestion record:

```json
{"target_id":"local","model_id":"new-model","artifact_record_id":"<ingestion-record-id>","executable":"llama-server","settings":{"context_size":4096},"gpu_layers":20}
```

Alternatively, replace `executable`, `settings`, and `gpu_layers` with
`"template_id":"existing-model"` to copy a restricted supported command and device environment
from an existing entry. Explicit mode may also supply `device_environment` as an array of
supported device visibility assignments. Unsupported options, template fields, and environments
are rejected, rather than silently discarded. No performance settings are supplied implicitly.
Only a nonempty block-style `models` mapping is supported. The proxy derives the model path from
the configured ingestion directory and record; the operator must mount the same path for the
backend and arrange access. A matching path does not prove matching mounts or access.

The response contains a redacted `preview`, an `artifact` observation, and a `review_revision`.
Inspect the requested source and command options before using the **proposal token** to send the
same request to `POST /management/v1/proposals/creation`, adding the three values returned above:

```json
{"target_id":"local","model_id":"new-model","artifact_record_id":"<ingestion-record-id>","executable":"llama-server","settings":{"context_size":4096},"gpu_layers":20,"revision":"<preview.revision>","artifact_revision":"<artifact.revision>","review_revision":"<review_revision>"}
```

The server recomputes the review; changed inputs, configured target binding, configuration or
artifact evidence return 409.
The review revision is a change detector, not proof that a person reviewed it. An artifact
observation is not proof of integrity, correspondence to the original download, backend access,
or loadability. The private proposal stores the explicitly selected executable path; responses do
not expose it or the generated command. Proposal-store errors may leave an uncertain creation
outcome; inspect the store before retrying.

The [protected apply route](Management-Apply-and-Rollback) uses the **write token** and all
acknowledgements. It rechecks the proposal, target, and recorded artifact, and creates a backup
before replacing the target. Advisory
locks coordinate cooperating processes only; the exclusive edit window must exclude other writers,
including writers to the model directory. Apply does not establish catalog exposure or model state.

After applying and allowing the backend to reload, the **proposal token** can request a separate
catalog check with `POST /management/v1/proposals/{id}/catalog`:

```json
{"backend_id":"local"}
```

The proxy derives the public ID from the selected configured backend's prefix and the proposal's
model ID, then checks the normal aggregated catalog, including peers. This explicitly requested
check may refresh backend `/v1/models` catalogs and, where configured, Ollama `/api/show`
enrichment. It uses configured backend credentials, not the management credential; backend
behavior outside the proxy's control may vary. The proxy does not request a model load, inference,
or benchmark. A default catalog failure returns an error, not an absent result.

`catalog` is `listed_when_checked` or `not_listed_when_checked` in the proxy response at
`observed_at`. Normal catalog caching, stale fallback, optional backend failures, earlier
client-supplied backend credentials, and duplicate public IDs can affect that response. Both
`upstream_freshness` and `selected_backend_relation` are `unknown`: choosing a backend does not
prove that it serves the management target or owns the matching ID. This check also does not prove
the proposal was applied or the backend reloaded. Loadability, loaded state, and effective settings
are reported as unknown.
