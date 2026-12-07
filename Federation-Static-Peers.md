# Configure static peers and exchange tokens

[Operator guide](Home) / [Federation](Federation)

## Experimental peer federation

The optional HTTPS peer listener serves `GET /peer/v1/report` and `POST /peer/v1/inference`.
Reports export cached catalog IDs from explicitly selected local backends. The report request itself
does not contact backends; owner-side refresh runs separately. Missing and incomplete evidence
remains unknown or partial. Optional mDNS discovery lists untrusted candidates only; reports are not
forwarded recursively. See the [node-agent contract](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/NODE-AGENT-CONTRACT.md) for report semantics.

```yaml
peer:
  node_id: node-a
  listen: "0.0.0.0:9293"
  tls_cert_file: /config/peer-cert.pem
  tls_key_file: /config/peer-key.pem
  local_backends: [default]
  peers:
    node-b:
      token: "<unique-peer-token-at-least-32-characters>"
      catalog_read: true
      diagnostics_read: true
      inference: true
      url: "https://node-b.example:9293"
      outbound_token: "<different-token-issued-by-node-b>"
      ca_file: /config/node-b-ca.pem
      route_inference: true
```

Use a unique, randomly generated token per peer, stored in protected runtime configuration, and
use TLS certificates trusted by the peer. Tokens must be distinct from configured diagnostics and
backend credentials. Peers authenticate with `Authorization: Bearer <token>`; a grant without
`catalog_read: true` cannot read reports. Only declare backends this node owns; a backend URL or
prefix does not establish ownership.
`inference: true` separately grants that peer permission to send inference to explicitly owned
backends. `route_inference: true` separately permits this node to send inference to the peer;
both directions default to false.
`diagnostics_read: true` separately permits that peer to receive backend readiness evidence in
reports; it requires `catalog_read: true` and defaults to false. It does not grant access to the
local diagnostics API or other diagnostic data.

### Validate the peer handoff

For the current manual onboarding flow, choose stable node IDs first, configure and verify each
node's certificate identity/trust and peer listener reachability, then exchange inbound and outbound
tokens out of band. The local `token` authorizes the remote node's requests to this node; the local
`outbound_token` is sent to the remote node and must match its `token`. Reciprocal links use distinct
tokens for the two directions. Enable only the scopes needed in each direction, configure the
counterpart independently, and pair identities separately; pairing alone does not create grants.
Validate the local file with `--check-config` and inspect a secret-free handoff summary with:

```sh
llama-catalog-proxy peer config plan --config /config/config.yaml
```

The planner reads and validates the existing configuration through the canonical config loader. It
reports configured directions, scope names, and counterpart field names, but does not show URLs,
credentials, or certificate paths, modify configuration, verify the other node's configuration, or
establish trust.

### Required fields and defaults

When `peer` is configured, `node_id`, `listen`, `tls_cert_file`, and `tls_key_file` are required;
`local_backends` and `peers` may be empty. `federation_id` opts into mTLS identity membership and
requires the local client CA/CRL files plus protected membership and audit directories. For each
peer grant, `token` is needed for inbound requests and `url` plus `outbound_token` for outbound
requests. Outside federation mTLS, outbound `ca_file` may be omitted only when system TLS roots are
appropriate. Federation mTLS requires both peer `ca_file` and `crl_file`. Every operation scope
defaults off; path service access/routes, owner-management grants, aliases, and backend ownership are
separately configured features.
