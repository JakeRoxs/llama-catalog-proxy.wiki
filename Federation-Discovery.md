# Discover peers with mDNS and enable dynamic grants

[Operator guide](Home) / [Federation](Federation)

## Discover peers with mDNS and enable dynamic grants

Optional mDNS/DNS-SD candidate advertisements and browsing require a federation-enabled peer listener
and a selected multicast interface. Configure `peer.discovery` explicitly on each node:

```yaml
peer:
  catalog_grant_directory: /var/lib/catalog-proxy/catalog-grants
  discovery:
    enabled: true
    interface: eth0
    advertise_url: https://proxy-a.local:9293
```

`advertise_url` is that node's own HTTPS peer-listener origin; its port must match `peer.listen`, and
the URL host must match a DNS/IP subject alternative name on the peer certificate. It is announced
only on the selected interface. List up to 64 candidates with
`llama-catalog-proxy peer discover --config /config/config.yaml`; its JSON `truncated` field reports
when more results may be available. Discovery output is untrusted and does not enroll a member, create
credentials, configure a peer grant, or activate inference/path/settings routes. Pair using
`peer join --discover-node-id <node-id>` and a protected one-time invitation. The proxy starts its
advertisement only when the feature is enabled; if the selected interface cannot advertise, it logs a
warning and continues without discovery. Changes to the discovery settings require a proxy restart.
The separate `catalog_grant_directory` must be owner-only (mode `0700`); its grant file is mode `0600`.
To poll paired members
without static peer URLs or bearer credentials, each receiving node must also grant `catalog_read`
explicitly through the federation admin UI or the local CLI:

```sh
llama-catalog-proxy peer catalog-grants create --node-id node-b --acknowledge
```

Grant on both sides for bidirectional catalog exchange. These grants bind to the current paired
certificate fingerprint; certificate rotation requires a fresh grant. Inference, diagnostics,
settings, and path-service access are not implied. When a matching static outbound `PeerGrant` URL is
present it remains the polling source; remove that static URL to use the dynamically discovered mDNS
endpoint. Static token/scope grants remain available for other peer operations.

### Authorize dynamic inference

Dynamic inference requires two additional, independent approvals. On the caller, catalog read must
already be granted, then explicitly allow routing to that node:

```sh
llama-catalog-proxy peer inference-grants create --node-id node-b --route-outgoing --acknowledge
```

On the receiver, explicitly allow that caller to invoke local inference:

```sh
llama-catalog-proxy peer inference-grants create --node-id node-a --allow-incoming --acknowledge
```

The inbound and outbound inference flags are independent and bind to the current paired certificate.
Catalog read never grants inference; revoking catalog read also disables outbound dynamic inference
because the caller needs fresh model identities, but does not revoke an independent inbound inference
grant. A configured static outbound peer URL takes precedence for its node. Diagnostics, settings,
and path-service operations remain separately authorized.

### Troubleshoot discovery

mDNS is link-local. Verify multicast reachability from the proxy's own network namespace, not just
from the host. Separate Docker bridges can isolate mDNS traffic even when the hosts can discover one
another. If the proxy containers do not share a multicast-capable network, leave discovery disabled
and use static `PeerGrant` configuration.
