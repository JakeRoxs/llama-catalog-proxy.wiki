# Review and track A/B variants

[Operator guide](Home) / [Benchmarks](Benchmarks)

## Experimental A/B variant workflows

Each A/B workflow configures exactly one variant against one target alias and model ID. An A/B
comparison of two variants is two workflows sharing one optional comparison ID (`abc-` followed by
32 lowercase hex characters); every workflow in a comparison must carry the same target/model
binding, and a new workflow that differs from an existing comparison's binding is rejected. The
journal lives in a private `ab-journal` subdirectory under the benchmark `report_directory` and
fails closed when `benchmark` is not configured, so A/B state is never invented.

Access is through the protected `/admin/` administrator UI (`configure_models` role) or its
same-origin API: `GET /admin/api/v1/management/ab/workflows` lists recorded workflows,
`POST /admin/api/v1/management/ab/workflows` creates one, and per-workflow actions use
`POST /admin/api/v1/management/ab/workflows/{workflow-id}/{action}` with
`propose`, `apply`, `confirm`, `measure`, `restore`, or `cancel`. Non-GET requests require the
session CSRF token. Creation requires a configured management target.

The lifecycle is explicit and manual:

- **Propose** (from `open`) validates a typed diff through the same preview rules as the
  [managed settings API](Management-Preview#experimental-local-configuration-read-and-preview) and is limited to
  the 12 curated settings. The proposal's target/model must match the workflow's persisted
  identity; a cross-target or cross-model proposal is rejected before anything is saved.
- **Apply** (from `proposed`) and **restore** (from `applied`, `confirmed`, or `measured`) each
  require all three acknowledgements — `acknowledge_review`, `acknowledge_disruption`, and
  `acknowledge_exclusive_window` — plus the proposal or backup store configured for managed
  writes. Each opens an audit transaction (`ab.workflow.apply` or `ab.workflow.restore`) and
  records intent and outcome journal snapshots. Other actions are recorded in the journal only;
  audit coverage is limited to apply and restore.
- The recorded apply outcome gates every later action. Only a `written` outcome with a
  durably recorded, valid backup reference reaches `applied` in a state where confirm, measure,
  and restore are legal; the API handler rejects the others with 409 regardless of the client,
  and the UI offers no action. An unknown outcome, or a written outcome whose backup reference
  was not durably recorded, routes to `needs_review` with outcome `unknown` (the written fact is
  preserved in limitations). A known `not_written` outcome stays in `applied` with outcome
  `not_written`: it can only be canceled — confirm, measure, and restore are rejected, and the
  UI offers no action, so inspect the journal record instead.
- Confirm, measure, and restore also re-resolve the backup record before advancing the journal:
  the stored backup must still exist and its target, model, proposal, and source revision must
  exactly match the workflow's persisted binding. The check fails closed — a missing record is
  404, a mismatched binding is 409, and a corrupt or unavailable backup store is 503 — and the
  written outcome is never relabeled; only the attempted action is rejected for inspection.
  Because the UI offers actions from the journal's recorded reference, it can still present an
  action for a record the server no longer resolves; the server then rejects it and the UI
  directs you to inspect before any retry. Restore then selects the target from the workflow
  binding, whose bound target the resolved record must equal.
- **Confirm** (from `applied`) requires `confirm_activation: true`, a written apply outcome, and
  a backup record that still resolves to the workflow's bound backup. It records, per variant,
  only that the operator confirmed the activation. It never verifies effective runtime settings,
  which remain unknown, and one variant's confirmation never carries into the other.
- **Measure** (from `confirmed`) links two distinct, pre-existing run report IDs that must
  already exist in the report directory. Both runs must be for the workflow's bound model and
  agree on backend, workload version, workload mode and retrieval settings, request-shaping
  settings, and cache evidence; the pair must also pass the same comparison validation a normal
  benchmark comparison applies. It also requires a recorded prior operator confirmation and a
  resolvable bound backup record. It does not launch benchmark jobs and does not validate serial
  job ordering; launching a normal benchmark run remains independently authorized through the
  OIDC `operate` role and the normal benchmark job flow.
- **Cancel** is available from `open`, `proposed`, `applied`, `confirmed`, and `measured`. For an
  `applied` workflow with a recorded `not_written` outcome, cancel is the only legal
  continuation.

Unknown or uncertain outcomes stop at `needs_review`: an uncertain apply/restore write, a written
outcome without a valid recorded backup reference, a corrupt journal record (including an older
unbound v2 record, since schema v3 requires the target/model binding on every snapshot), a
sequence gap, or an unresolved open intent all surface as `needs_review` with an unknown outcome,
the workflow then offers no actions in either the API or the UI, and there is no automatic resume
or resolve route and no resolve endpoint. Inspect the workflow's journal record read-only and
decide recovery deliberately; nothing is retried automatically.

This is not an automatic sequential A/B runner. Nothing schedules or launches benchmark runs,
waits for their completion, advances phases for you, or proves that a variant was effective at
runtime.
