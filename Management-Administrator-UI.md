# Set up administrator sign-in and roles

[Operator guide](Home) / [Management](Management)

## Experimental administrator web UI

Configure `management_ui` to enable `/admin/` and authenticate local users through OIDC.
The UI is separate from the [machine-to-machine management listener](Management-Preview).

### Roles at a glance

| Role | Access |
| --- | --- |
| `view` | Catalog, peer receipts, bounded request aggregates, recent activity, and protected benchmark reads and comparisons. The activity panel is manually refreshed from in-memory `request_history`; it is not a process-log viewer. |
| `operate` | [Start or cancel benchmark jobs](Benchmarks-Web-UI#benchmark-roles-and-request-checks). Browser benchmark operators also need `view`. |
| `configure_models` | Same-origin typed proposal, recovery, apply, and operation-status APIs. Every remote mutation still requires an owner grant. |
| `administer_federation` | Create or join invitations, revoke paired identities, approve or revoke target-scoped settings grants, and use the panels below. Does not grant peer operation scopes. |

### Federation panels

- A read-only onboarding readiness panel backed by
  `GET /admin/api/v1/federation/onboarding/discovery` and
  `GET /admin/api/v1/federation/onboarding/plan/{nodeID}`. Discovery candidates are explicitly
  untrusted mDNS hints; the panel never pairs, grants, or enrolls. CA/CSR issuance, private-key
  protection, CRL publication, and service restarts remain manual operator-PKI steps. See
  [onboarding readiness](Federation-Pairing#onboarding-readiness-panel).
- An owner review panel backed by `GET /admin/api/v1/management/owner/proposals`,
  `POST /admin/api/v1/management/owner/proposals/cleanup`, and
  `GET|POST /admin/api/v1/management/owner/operations/{proposalID}/{operationID}[/review]`.
  Review of an unknown delegated-operation outcome records only that review; the outcome stays
  unknown and no retry is enabled. See [remote settings delegation](Federation-Settings-Delegation#remote-settings-delegation).

All panel mutations use the same per-session CSRF token and same-origin enforcement as the other
admin BFF actions; GET inspection routes require only the authenticated `administer_federation`
session. No secrets, tokens, or credential values are returned by these panel APIs. Pairing changes
only identity membership; it does not grant operation scopes. Owner settings grants support two
explicit higher-risk opt-ins — the all-model `model_ids:["*"]` scope and until-revoked (no-expiry)
grants — each requiring its own checkbox confirmation on top of the normal grant confirmation, and
each remaining bound to the same requester/backend/target tuple. Finite expiries remain the
recommended default; see [remote settings delegation](Federation-Settings-Delegation#remote-settings-delegation) for
the full boundary and the both-nodes-compatible-version requirement. No general YAML editor or
remote shell is available.

### Configure the OIDC client

Register a confidential OIDC client with authorization-code flow and PKCE S256. Its exact callback URI
must match `redirect_url`:

```yaml
management_ui:
  issuer_url: "https://identity.example/"
  client_id: "catalog-proxy"
  client_secret: "<secret-from-protected-runtime-config>"
  redirect_url: "https://catalog.example/admin/auth/callback"
  groups_claim: groups
  role_groups:
    view: ["catalog-viewers"]
    # Optional: grants benchmark job start/cancel; browser operators also need view.
    operate: ["benchmark-operators"]
    administer_federation: ["federation-admins"]
    configure_models: ["model-configurators"]
```

`issuer_url` must use HTTPS. `redirect_url` must also use HTTPS unless you explicitly
[opt in to HTTP](#trusted-network-http-opt-in). Keep `client_secret` in protected runtime
configuration, separate from machine credentials, and never commit it.

Map only groups that should have local UI access. The default scopes are `openid profile email`.
Set `groups_claim` if your provider uses a different claim name.

Benchmark Lab uses the same OIDC session. Benchmark POST requests require a valid per-session
CSRF token and same-origin enforcement. See [benchmark configuration and migration](Benchmarks-Web-UI).

### Inspect macro metadata

The admin page exposes typed settings only, never raw YAML. Its explicitly invoked macro metadata panel calls
`POST /admin/api/v1/management/settings/macros` under the same `configure_models` session and CSRF
boundary and records `settings.macro.read` audit events. It reports declaration names, scope,
scalar type, per-scope declaration index, effective order, global overrides, self/forward-reference
hints, and path-only use sites for shared root configuration plus the selected model. It reports
recognized references to declared/reserved macros and environment variable names, but never macro
values, raw YAML, raw mapping keys, or resolved environment values. It is not an all-model impact
analysis and does not claim effective runtime behavior.

### Session lifetime and restart behavior

The default session lifetime is eight hours absolute and 30 minutes idle; configured absolute lifetime
must be 5 minutes to 24 hours and idle lifetime must be at least one minute and no greater than the
absolute lifetime. Sessions and login transactions are bounded and held only in process memory, so a
restart clears them. By default the session cookie is Secure, HttpOnly, SameSite=Lax, and
session-bound. The HTTP opt-in below removes the Secure attribute. Changing `management_ui`
authentication settings requires a restart. Provider failure returns an error rather than allowing
anonymous access.

### Trusted-network HTTP opt-in

By default the administrator UI must be served over HTTPS. For a trusted-network deployment without
TLS termination, `management_ui.allow_http_origin: true` opts plaintext same-origin requests into the
admin UI's ingestion, creation, and catalog workflows, allows an HTTP `redirect_url`, and issues the
session and login cookies without the Secure attribute. Configure `redirect_url` to match the
browser-facing admin origin and register that exact callback URI with the OIDC provider:

```yaml
management_ui:
  issuer_url: "https://identity.example/"
  client_id: "catalog-proxy"
  client_secret: "<secret-from-protected-runtime-config>"
  redirect_url: "http://catalog.example/admin/auth/callback"
  allow_http_origin: true
  role_groups:
    view: ["catalog-viewers"]
```

The OIDC `issuer_url` stays HTTPS-only in both modes, so the token exchange never travels over
plaintext HTTP. Plaintext mode exposes the OIDC callback parameters, session cookie, and CSRF token
to anyone on the network path; it is only suitable for trusted networks, and HTTPS remains the
recommended deployment. Machine-management APIs and peer routes stay HTTPS-only and keep their
separate bearer credentials regardless of this setting.

The application enforces the session and role checks itself; it does not trust forwarded-user headers.
Serve `/admin/` over a trusted HTTPS origin unless `allow_http_origin` is explicitly set, and
restrict direct access to the plain-HTTP listener to trusted networks. Reverse-proxy authentication
alone does not protect a directly reachable listener. Existing machine APIs continue to use their
separate bearer credentials; those credentials must not be copied into browser code or storage.
