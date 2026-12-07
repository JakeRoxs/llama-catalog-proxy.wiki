# Pair nodes and manage grants

[Operator guide](Home) / [Federation](Federation)

## Pairing and grants

An authorized local `administer_federation` user can create an invitation and join another node from
the `/admin/` pairing panel. Before joining from the panel, list the issuing node's HTTPS origin in
the joining node's server configuration:

```yaml
peer:
  pairing_join_origins:
    - https://node-a.example
```

The panel accepts only those configured destinations (an optional trailing slash is ignored).
An omitted or empty list disables web joins, but not invitation creation. The CLI does not require
this allowlist and uses the same pairing store. Run it as the proxy service account, which must own
the protected membership directory:

```sh
llama-catalog-proxy peer invite create --config /config/config.yaml --node-id node-b
llama-catalog-proxy peer invite list --config /config/config.yaml
llama-catalog-proxy peer join --config /config/config.yaml --url https://node-a.example \
  --expected-node-id node-a \
  --invitation-file /run/private/node-a-invitation.json
llama-catalog-proxy peer members list --config /config/config.yaml
llama-catalog-proxy peer members revoke --config /config/config.yaml --node-id node-b
```

### Join using an mDNS candidate

When mDNS discovery is enabled, `peer join` can select a candidate without manually supplying its
URL:

```sh
llama-catalog-proxy peer join --config /config/config.yaml --discover-node-id node-a \
  --invitation-file /run/private/node-a-invitation.json
```

The selected node ID is checked against the peer's TLS identity before the invitation is submitted.
Pairing still requires the protected one-time invitation; truncated candidate lists and ambiguous
multiple endpoints for one node ID are rejected. This avoids manually supplying the URL for pairing,
but it does not itself grant catalog access. With `catalog_grant_directory` configured, report clients
are created automatically for currently paired identities that have an active, separate catalog-read
grant; endpoints are resolved from mDNS during refresh. A static outbound `PeerGrant` takes precedence
for its node. Dynamic inference uses separate per-peer caller and receiver grants, as documented below;
catalog access never implies inference permission.

### Authorize both inference directions

For dynamic inference, grant caller routing only after catalog read is approved on that caller:

```sh
llama-catalog-proxy peer catalog-grants create --node-id node-b --acknowledge
llama-catalog-proxy peer inference-grants create --node-id node-b --route-outgoing --acknowledge
```

On `node-b`, separately approve inbound inference from `node-a`:

```sh
llama-catalog-proxy peer inference-grants create --node-id node-a --allow-incoming --acknowledge
```

`route_outgoing` and `allow_incoming` are distinct permissions bound to the paired certificate
fingerprint. Both sides must grant their direction; catalog-read access is still separate. Revoking
catalog read also disables outbound dynamic inference because model discovery depends on its reports;
it does not revoke inbound inference. Diagnostics, settings, and path-service operations require their
own grants.

### Protect invitations and revoke access

The `invite create` JSON output includes the one-time secret code. Transfer it out of band and keep
any temporary file owner-only (for example, create it under `umask 077`). `peer join` accepts either
that JSON output or the raw code from a protected regular file; it deliberately does not accept the
secret as a command-line argument. The web panel displays a new code only once, and its invitation
list never returns codes. Create and join actions use the same pairing store as the CLI, so concurrent
operations serialize safely across processes.

Both interfaces perform only identity pairing. They do not add catalog-read or other operation grants.
An administrator must explicitly grant catalog read through the admin panel or `peer catalog-grants`
CLI; static bearer-token and operation grants remain separately configured. Revoking a paired member
immediately blocks it locally and prevents re-pairing with that revoked certificate. Also revoke any
active catalog-read grant, remove or rotate configured static bearer grants, and follow the operator
PKI's revocation procedure for complete credential revocation.

## Onboarding readiness panel

When `management_ui` is configured, `administer_federation` users also see a read-only
onboarding-readiness panel in `/admin/`. It calls two BFF endpoints on the admin origin, both
GET-only and rejecting query parameters. Both endpoints record an audit event and fail closed with
HTTP 503 when the audit store is unavailable, so discovery and plan lookups do not proceed without
audit evidence:

- `GET /admin/api/v1/federation/onboarding/discovery` performs a bounded mDNS browse using the
  loaded `peer.discovery` settings; the request cannot choose an interface or timeout. It returns
  up to 64 candidates with an explicit `untrusted: true` marker and a `truncated` flag. It fails
  closed when discovery is disabled, unconfigured, busy, or errors.
- `GET /admin/api/v1/federation/onboarding/plan/{nodeID}` returns a secret-free handoff summary
  for one configured peer: coupling direction, scope names, and configured/not-configured flags
  for URL, tokens, CA trust, and CRL. Token values, endpoint URLs, and certificate paths are
  never returned. A node without a configured grant returns not found; nothing is inferred.

The panel never pairs, grants, enrolls, refreshes peers, or writes configuration. Selecting a
discovered candidate only fills the plan form with its node ID; pairing still requires the
protected one-time invitation flow above. Selecting a candidate is not authentication. Certificate
issuance, CA/CSR handling, private-key generation and protection, CRL publication, and remote
service restarts remain manual operator-PKI steps outside the panel and wizard.
