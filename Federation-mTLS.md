# Set up operator-CA mTLS

[Operator guide](Home) / [Federation](Federation)

## Optional operator-CA mutual TLS identity

For CA-verified peer identities, configure the same federation ID and operator CA bundle on every
member. Each node must generate and protect its own private key locally. Have the operator-managed CA
issue a certificate for that node with both `serverAuth` and `clientAuth` extended usages and exactly
one federation identity URI SAN, `spiffe://<federation-id>/node/<node-id>`. Never copy a node private
key to another host or put a CA private key in proxy configuration.

### Generate a key and CSR

On the node, generate a key and CSR locally (replace the federation and node IDs with the configured
values). The CA must enforce the URI SAN and both TLS usages in its signing profile; requested CSR
extensions are not trusted as CA policy:

```sh
umask 077
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out node-a-key.pem
openssl req -new -key node-a-key.pem -subj "/CN=node-a" \
  -addext "subjectAltName=URI:spiffe://lab.example/node/node-a" \
  -out node-a.csr
```

### Install the issued certificate

After the external CA issues the certificate, install its leaf and any required intermediates in
`tls_cert_file`, keep the matching private key at `tls_key_file`, and restart to enable the mTLS
identity mode. The private key never leaves that node.

```yaml
peer:
  federation_id: lab.example
  client_ca_file: /config/federation-ca.pem
  client_crl_file: /config/federation.crl.pem
  crl_max_age: 24h
  membership_directory: /var/lib/llama-catalog-proxy/federation
  audit_directory: /var/lib/llama-catalog-proxy/audit
  catalog_grant_directory: /var/lib/llama-catalog-proxy/catalog-grants
  tls_cert_file: /config/node-a-cert.pem
  tls_key_file: /config/node-a-key.pem
```

`client_ca_file` and `client_crl_file` verify incoming client chains and revocation. For each outbound
peer, `ca_file` and `crl_file` verify that peer's server chain and revocation; the local
`tls_cert_file`/`tls_key_file` pair is also sent
as the client identity (include required intermediate certificates after the leaf in the PEM
certificate file). Both sides check the exact federation/node URI and the paired certificate
fingerprint. Outbound mTLS peer transports do not reuse connections, so a membership removal or CA
rotation is checked on the next request. Static `PeerGrant` requests still require their bearer token
and independently configured scope. Dynamic catalog polling accepts bearer-free `/peer/v1/report`
requests only when the mTLS identity is currently paired and an explicit `catalog_read` grant matches
that certificate fingerprint. Dynamic inference similarly requires separate caller `route_outgoing`
and receiver `allow_incoming` grants; neither scope is implied by the other or by pairing. Remove a
static outbound URL for a node when using its dynamically discovered endpoint. Existing peers must be
provisioned with certificates before enabling mTLS on either side.

### Maintain trust and revocation

Use short-lived certificates (maximum 30 days) and current CA-signed CRL bundles. Every issuing CA in
the chain must have a signed CRL in the configured bundle; missing, untrusted, revoked, future-dated,
or stale CRLs fail closed. Use full CRLs; delta/indirect CRLs and unsupported critical CRL extensions
are rejected. The default `crl_max_age` is 24 hours; configure between one minute and 30
days to match the CA's publication cadence. Global certificate revocation requires distributing the
new CRL to every node. A local membership revoke blocks that node immediately but is not a substitute
for CA revocation at other nodes.

Certificate issuance, trust-root distribution, CRL publication, and renewal remain operator-PKI
responsibilities; the proxy does not fetch CRLs or OCSP. CA, CRL, and node certificate files are loaded
at startup/config reload; replacing file contents alone does not reload them. Freshness is checked on
each mTLS request, so an in-memory CRL fails closed after its `nextUpdate` or configured max age.
Membership and permission grants remain separate: paired identity membership is stored in the protected
`membership_directory`, while operation scopes remain explicit peer grants. The directory must
already exist with owner-only permissions; updates are serialized across local CLI and proxy
processes, and the membership record file is written with mode `0600`. Pairing state permission/owner
checks are currently supported on Linux, macOS, FreeBSD, OpenBSD, and NetBSD; other operating systems
fail closed until an equivalent ACL verifier is available. Invitations are not scope grants.
