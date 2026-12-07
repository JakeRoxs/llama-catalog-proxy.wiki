# Configure the web UI and run a benchmark

[Operator guide](Home) / [Benchmarks](Benchmarks)

## Experimental benchmark web UI

The optional UI at `/benchmark/` uses the same
[OIDC session as the administrator UI](Management-Administrator-UI).
Configure `management_ui` and enable the diagnostics API before adding the benchmark configuration:

```yaml
diagnostics_api_key: "<distinct-diagnostics-key>"
benchmark:
  proxy_origin: "http://127.0.0.1:8080"
  report_directory: /benchmark-runs
```

`proxy_origin` must be the configured proxy's loopback or private-IP HTTP(S) origin, reachable
from inside the container. Diagnostics must be enabled and the chosen backend/model must have
fresh, unique readiness evidence; if that evidence is unavailable, the run fails closed. The
proxy origin is fixed by the operator, not selected by the browser. The report directory must
already exist, be owned by the proxy user, have no group/world permissions, and be separate from
management targets and stores. Mount a dedicated persistent directory read-write there. The UI
currently supports Linux only.

### Protect the listener

**Secure the listener before use.** The proxy listener itself is HTTP: use HTTPS termination at
Traefik or another trusted reverse proxy and restrict direct untrusted access to the HTTP listener
and its network. OIDC uses HTTPS and Secure cookies by default; see the
[trusted-network HTTP opt-in](Management-Administrator-UI#trusted-network-http-opt-in).
Setting `benchmark.public_read_only: true` exposes only the saved-run summary listing
(`GET /benchmark/v1/runs`) without authentication. Leave it off unless those summaries are safe to
share. Changes to benchmark configuration, `management_ui`, or the diagnostics key require a restart.

### Upgrade from benchmark tokens

1. Remove `benchmark.token` from the YAML before starting the new version. The configuration loader
   rejects the removed field, and old benchmark bearer credentials no longer authorize requests.
2. Configure `management_ui`. Map `view` for report access and also map `operate` for users who
   need to run benchmarks in the browser.

The benchmark CLI still uses its separate diagnostics credential.

### Start a run and check its status

Opening the UI or signing in does not start inference. The selectors use the cached catalog of
backends configured directly on this proxy. For a federated model, open Benchmark Lab on the node
that owns the model so preflight can use that node's readiness evidence. Selecting a catalog entry
does not mean its model is ready; the benchmark requires fresh readiness evidence before sending
inference. Review the limits, explicitly
acknowledge possible interference, and select **Start benchmark**. At most
one job runs per proxy process. Canceling is asynchronous and may produce a partial report. Job
status retains only the latest job in memory and is lost on restart; reports remain in the mounted
directory. A failed or interrupted report write has an unknown outcome and exposes the attempted
run ID for inspection. After a lost response or interruption, inspect current job status and report
history before retrying; execution is not exactly-once. Listing is limited to 100 reports selected
by file modification time and fails explicitly if the directory exceeds 2,048 entries. Run inspection
shows per-sample elapsed time and diagnostic outcomes; unavailable observations remain unknown.

### Direct API access

The authenticated API provides `GET /benchmark/v1/catalog` (cached backend IDs and canonical public
model IDs; no readiness guarantee), `POST /benchmark/v1/jobs`, `GET /benchmark/v1/jobs/current`,
`GET /benchmark/v1/jobs/{id}`, `POST /benchmark/v1/jobs/{id}/cancel`,
`GET /benchmark/v1/runs`, `GET /benchmark/v1/runs/{id}`, and
`POST /benchmark/v1/compare`. The job request requires `backend`, `model`, and
`"allow_interference": true`; optional limits remain bounded by the existing runner.
Comparisons preserve missing sample counts and label unsupported evidence. Catalog discovery does
not explicitly load models or change proxy configuration. If model
readiness changes after preflight, an inference request may nevertheless cause backend-side loading.

### Benchmark roles and request checks

- **View and compare:** Protected reads and comparisons require a local OIDC session with `view`.
- **Start or cancel:** Job mutations require `operate`. The browser uses
  `POST /admin/api/v1/benchmark/jobs` and `POST /admin/api/v1/benchmark/jobs/{id}/cancel`.
- **All POST requests:** Provide a valid per-session CSRF token and use the same origin.
  Starting a run still requires explicit acknowledgement of possible interference.

Role and CSRF denials are audited when an audit store is configured. Job status and reports remain
the record of successful actions and their outcomes.
