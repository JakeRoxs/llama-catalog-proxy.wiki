# Delegate remote settings

[Operator guide](Home) / [Federation](Federation)

## Remote settings delegation

Remote settings delegation requires an operator-owned target. An owner associates an explicitly
owned backend with a local management target using `peer.management_targets`, for example
`management_targets: {local: llama-swap}`. This binding is not evidence that the backend actually uses
that target. `manage_settings: true` is a coarse per-peer ceiling; mTLS peers additionally require an
owner grant bound to the paired requester, backend, target, and model scope, either with a finite
expiry or the explicit until-revoked opt-in below. Grants
never enable inference, path services, trust changes, or arbitrary commands. Legacy bearer-only peers
retain the existing static scope behavior during migration. The outgoing `route_management: true`
setting only allows the requester node to contact that configured peer; it does not grant owner-side
permission.

The owner grants targeted model settings through the local OIDC administrator panel/API or the local
service-account CLI. Browser initiation requires the `configure_models` role; a non-browser caller
continues to use `management.delegation_token`. Grant creation/revocation requires the local
`administer_federation` role or service-account access. The existing 023 proposal/review/apply flow
remains authoritative, and both the static `ManageSettings` ceiling and current durable target/model
grant are checked on each proposal, recovery, apply, and operation lookup. Revocation blocks the next
authorization check; it does not cancel a write already past its authorization boundary.

The CLI grant commands are `peer grants create`, `peer grants list`, and `peer grants revoke`. The
create command requires a requester node, locally owned backend, comma-separated model IDs, and a
bounded expiry — unless the explicit until-revoked opt-in below is chosen. A confirmation flag is
required because this changes owner authorization.

### All-model and until-revoked grant opt-ins

Both scopes are explicit higher-risk opt-ins; the recommended default remains a finite expiry of
5 minutes to 90 days with an explicit model list.

- **All-model scope.** The reserved value `*` is valid only as the sole entry in `model_ids`
  (CLI: `--models *`; API: `model_ids:["*"]`). A mixed or duplicated wildcard list is rejected.
  An all-model grant is not authorization of every node: it remains bound to the same
  requester node, backend, target, and `manage_settings` ceiling tuple, and each additional paired
  node needs its own explicit grant. It also does not let the requester propose models absent from
  the owner's target configuration: it covers every model that exists on that configured target
  when requested, including models added later, and a proposal for a model not present in the
  target still fails the normal target/review checks. Wildcard grants audit with a blank model ID
  rather than a fake identity.
- **Until-revoked scope.** API creation sets `until_revoked:true` with an empty `expires_in`;
  the CLI passes `--until-revoked`, which cannot be combined with an explicit `--expires-in`.
  A zero/omitted `expires_at` means no expiry: the grant stays active until explicitly revoked
  through `peer grants revoke` or the owner grant panel's revoke control. The admin UI requires a
  separate acknowledgment checkbox in addition to the normal grant confirmation. Finite expiry
  remains the default; no-expiry never lapses on its own, so plan the manual revocation before
  granting it.
- **Compatibility.** These semantics require both nodes to run a compatible version. An older
  requester validates a received grant's expiry strictly and rejects a no-expiry record
  fail-closed, so an until-revoked grant stops working on a not-yet-upgraded requester. Upgrade
  both ends before creating or relying on until-revoked grants; the grant JSON schema is unchanged
  and no migration is required.

The grant JSON schema, store layout, and revocation path are unchanged; these opt-ins only widen
what an existing owner grant may cover.

When `management_ui` is configured, `administer_federation` users also get a read-only owner review
panel on the admin origin, distinct from the `configure_models`-gated delegation APIs:

- `GET /admin/api/v1/management/owner/proposals` lists expired orphaned delegated review
  candidates from this node's protected stores. It is a store query; cleanup is an explicit,
  separate `POST /admin/api/v1/management/owner/proposals/cleanup` action that removes only the
  explicitly named IDs, rechecking expiry and operation-ledger absence. Cleanup never retries or
  re-sends a mutation.
- `GET /admin/api/v1/management/owner/operations/{proposalID}/{operationID}` inspects one exact
  operation; a proposal/operation mismatch with this owner node returns not found.
- `POST /admin/api/v1/management/owner/operations/{proposalID}/{operationID}/review` records that
  an unknown outcome was reviewed. It requires both explicit acknowledgements and stores only the
  review record. The outcome remains unknown: review never resolves it and there is no retry
  route anywhere in the panel.

These BFF routes call the local delegated stores in-process; they do not forward to the
management listener and never surface the backup token. Role and CSRF denials are recorded as audit
events, and every route here fails closed with HTTP 503 when the audit store is unavailable rather
than proceeding without audit evidence. The machine-to-machine management-listener routes in
[management](Management) keep their separate bearer credentials; browser review actions here
add no new credential exposure.

For owner-side delegated management, `management.delegated_store` uses separate protected directories:

```yaml
management:
  delegated_store:
    proposal_directory: /state/delegated-proposals
    operation_directory: /state/delegated-operations
    grant_directory: /state/delegated-grants
```

An existing `backup_store` is required. The proposal, operation, grant, and backup directories must
already exist, be owned by the proxy user with no group/world permissions, and be separate from each
other, targets, ingestion data, and benchmark reports. In mTLS mode, `grant_directory` is required
when any peer has `manage_settings: true`. Preserve each store and the operation-store clock marker
across restarts. Stale backup restoration is not auto-detected; follow the
[federation recovery procedure](Federation-Recovery#federation-backup-and-recovery) and re-issue
identities if current state is uncertain. The protected owner-grant and
model-target store operations are currently supported on Linux; other platforms fail closed.

Adding the listener, changing its address or node ID requires a restart. Scope ceilings, target
bindings, CRL max age, and TLS/CRL paths reload with the configuration; removing `peer` disables peer
access. Certificate/CRL contents are reloaded when the configuration file changes. Invalid reloads
retain the previous configuration. The client listener reserves `/peer` while the peer listener is
configured at startup, preventing peer credentials sent to that path from reaching a backend.
