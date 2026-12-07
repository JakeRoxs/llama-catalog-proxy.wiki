# Ingest and register a model in the admin panel

[Operator guide](Home) / [GGUF Ingestion](GGUF-Ingestion)

## Administrator panel ingestion and registration

An operator signed in to the `/admin/` panel with the `configure_models` role can run the same
ingestion and new-entry workflows from the browser. The panel calls in-process same-origin adapters
under `/admin/api/v1/management/ingestion/*` and
`/creation/*`; it does not re-enter the TLS management listener, and management bearer tokens
(preview, proposal, ingestion, backup) are never sent to or stored by the browser. Non-GET actions
require the session CSRF token; GET status reads do not. The adapters mirror the management
listener's exact validation, single-job serialization, and error dispositions. Plaintext same-origin
requests to these adapters are accepted only when the administrator UI's `allow_http_origin`
opt-in is set (see [Administrator UI](Management-Administrator-UI#experimental-administrator-web-ui)); the
plain-HTTP ingestion listener and peer routes remain HTTPS-only either way.

From the panel the operator can:

- Start a download job with the explicit `reject` policy (download only when the destination does
  not exist), watch the single current job, or request cancellation. The record list and its
  acknowledge action expose the same review flow as the API.
- Adopt an existing file (the `adopt` policy) with the explicit unverified-source acknowledgement.
  Adoption is read-only: it applies the configured per-file `max_bytes` limit and job timeout,
  computes SHA-256, and inspects GGUF metadata, but skips the directory size-quota and
  free-space-reserve checks that apply to downloads. It does not prove upstream identity, content
  integrity, or loadability.
- Replace an existing file with the replacement acknowledgement and exclusive-window
  acknowledgement. The staged artifact is inspected, the old file rechecked, and the swap is
  atomic, but the **old artifact is not retained** — no backup or quarantine copy is created.
  Both files must fit simultaneously. The exclusive window is operator-enforced: the advisory
  lock only coordinates cooperating ingestion jobs; the operator must exclude arbitrary external
  writers for the entire job.
- Register a model end to end: preview, proposal creation with the returned review revisions,
  read-only verification, apply, and a post-apply catalog check. Apply and rollback each require
  three separate acknowledgements (review, disruption, exclusive window) before execution.
  Verification is a point-in-time recheck, not an apply authorization.
- Roll back a managed write from a backup. Rollback carries the same three acknowledgements and
  does not prove the backend reloaded or that the previous settings are effective.

Uncertain or interrupted records (unknown publication, uncertain durability, failed cleanup, or
crash during record write) block new jobs until the operator inspects and acknowledges each record
from the panel; acknowledgment records the review, it does not resolve the outcome or verify the
artifact. Some record-store failures or stale `.record-*.tmp` files cannot be resolved from the
panel: the record store refuses startup until an operator examines and resolves the unexpected file
offline after stopping the proxy. Do not retry blindly after an error, timeout, or interruption.

**Audit fail-closed:** high-impact mutations (job start, cancellation, record acknowledgment,
proposal creation, apply, rollback) require the local audit store and peer state before execution
and return "audit store unavailable" (`503`) when either is missing or cannot be written, so the
mutation never runs without an audit trail. If audit **completion** fails after a mutation has run,
the response is "audit completion unavailable; outcome unknown" (`503`): inspect the audit event
and the target state before retrying rather than repeating the action.

**Catalog check vs readiness.** The post-apply catalog check is explicitly requested and
point-in-time only: it reports `listed_when_checked` or `not_listed_when_checked` at `observed_at`,
and returns `upstream_freshness`, `selected_backend_relation`, `loadability`, `loaded_state`, and
`effective_settings` each as the literal value `unknown`. When the model is listed,
the panel offers a benchmark link that navigates to `/benchmark/#model=<public-model-id>`; this
only prefills the benchmark UI form. Nothing is inferred or launched by opening the panel, starting
a job, applying a proposal, or following the link. Catalog exposure is not readiness or runtime
activation.
