# Inspect local audit evidence

[Operator guide](Home) / [Federation](Federation)

## Local audit evidence

`audit_directory` is required when `peer.federation_id` is enabled. Its owner-only store keeps local
audit events for 30 days, up to 10,000 records, 16 MiB total, and 2 MiB per day. It records
action/outcome, relevant node/target/model IDs, and OIDC issuer/subject for
verified local browser actions. Local CLI events identify the service-account UID. Remote peer actions
record the verified requester node while the human user is explicitly `unknown`; no user assertion or
browser identity is forwarded between nodes. Bearer tokens, invitation codes, settings values, raw
YAML, and inference content are never stored in audit events.

The audit UI/API is restricted to `administer_federation`. Privileged actions fail before execution if
a start record cannot be durably stored; if completion cannot be recorded after an action, the event
remains `started/unknown` and the outcome must be inspected rather than retried automatically. The log
is protected local evidence, not a signed tamper-proof export; use a separate host audit/backup system
for independent retention. If its capacity is reached, new privileged actions fail closed.

## Federation backup and recovery

`membership_directory/pairing.json` contains paired node IDs, current certificate fingerprints,
revoked fingerprints, invitation hashes, and consumed-invitation replay evidence. It does not contain
private keys, raw invitation codes, peer bearer grants, or CA keys. Treat it as protected identity
state, and back it up separately from configuration, CA/CRL files, audit records, and operation stores.
The proxy cannot detect a restore of the entire host to an old snapshot; a stale but not-yet-expired
CA-signed CRL can permit revocation delay up to the configured `crl_max_age`.

After any restore where current identity/revocation state cannot be proven:

1. Keep peer communication disabled while checking the current CA CRL and the restored member list.
2. If state freshness is uncertain, do not restore the old `pairing.json` as active trust. Have the CA
   revoke prior certificates and issue new short-lived node certificates, then distribute the current
   CRL to every node.
3. Start with an empty protected membership store and re-pair using new one-time invitations.
4. Reapply peer operation scopes separately; pairing itself never restores scopes or bearer tokens.

If the current CA CRL is absent, invalid, or stale, mTLS verification fails closed. The local CLI can
revoke and re-pair identities when OIDC is unavailable, but it cannot replace the operator CA's global
revocation action.

During an IdP outage, the web panel denies login rather than falling back to anonymous access; the
local service-account CLI remains available for membership revoke/re-pair. During a CA or network
outage, existing peer traffic works only while its certificate and loaded CRLs remain valid; after
`nextUpdate`/`crl_max_age`, federation traffic fails closed and report receipts become stale. Local
catalog and non-peer operations remain independent of a central dashboard or CRL-distribution service.

## Certificate renewal

Renew before the current 30-day certificate expires. There is no implicit overlap: a local invitation
re-pair replaces the member fingerprint and records the old fingerprint as revoked. For a multi-node
federation, update each owner's member record with the new certificate and distribute/reload the CA CRL
on every node. Until the updated CRL is loaded, stale-policy acceptance is bounded by `crl_max_age`;
there is no automatic global propagation.

1. Generate a fresh key and CSR on the node, have the operator CA issue a certificate with the same
   federation/node URI, and prepare the updated CRL.
2. Create a new one-time invitation for that existing node ID on each peer that stores its identity.
3. Install the new cert/key on the renewing node, update its CRL files, and restart/reload it. Use the
   CLI `peer join` or the OIDC pairing panel to consume each invitation; peer grants/scopes remain
   unchanged.
4. Install and reload the current CRL and certificate bundle on every node. Verify the policy panel is
   fresh and the report receipt status recovers before removing old backup material.
