# Configure GPU admission and release checks

[Operator guide](Home) / [ComfyUI](ComfyUI)

## GPU admission and release

An owner may configure the code-only release verifier with explicit free-VRAM evidence thresholds:

```yaml
peer:
  comfyui_lease:
    release_timeout: 2m
    poll_interval: 500ms
    queue_idle_samples: 2
    minimum_free_vram_bytes:
      "cuda:0": 2147483648
    # Optional: opt these exact local backend IDs into proxy-only admission.
    # Include the backend selected by path_routes: /comfyui.
    admission_backends: [comfyui_scheduler, other_gpu_backend]
```

With `admission_backends` omitted, this remains a code-only release verifier and must only be invoked
after an external scheduler has closed admission. With it configured, eligible requests forwarded
through catalog-proxy use the in-process coordinator: initial `unknown` state is reconciled on the
first eligible request; an accepted ComfyUI prompt activates its lease; and a competing request waits
for queue drain, one `/free` request, and repeated configured VRAM observations before forwarding.
The verifier retries observations, not `/free`. Non-2xx or ambiguous first-prompt outcomes leave the
state unknown. A competing backend load failure is returned normally and does not automatically retry
the request or release operation.

### Which requests are gated

The coordinator applies to requests under the `/comfyui` scheduler path and recognized llama-swap
model-dispatch routes, including model inference endpoints, model-specific GET endpoints such as
`GET /props`, and `/upstream/{model}/...`. ComfyUI scheduler-path requests acquire or reuse the lease;
the UI root is served directly without a model-state transition when its persistent origin is already
available. Recognized model-dispatch requests release the lease before forwarding. Other
traffic, including the llama-swap UI/static files, read-only status APIs, and management/control
endpoints, passes through without lease transitions. Keep the classifier aligned with the deployed
llama-swap model route table: newly added or custom model-loading routes are not automatically gated.
This is a best-effort gate for requests that pass through this proxy. It cannot stop direct llama-swap
clients, operator/management actions, startup preloads, autonomous scheduler activity, or GPU work on
other paths. It does not establish host-wide exclusivity or preserve ComfyUI's process/container.

`admission_backends` is opt-in and requires the `/comfyui` path backend to be listed. Use backend IDs
that actually represent the conflicting workloads in this deployment; configuration cannot prove
that they cover all GPU users. A release failure leaves the coordinator blocked; automatic `/free`
retry is deliberately disabled, and recovery currently requires restarting the proxy and obtaining
fresh evidence. No llama-swap or ComfyUI changes are required or made by this proxy-only mode.

### Run the standalone release check

Without runtime admission configured, the verifier may still be invoked explicitly, for example from
a separately approved scheduler stop hook:

```sh
llama-catalog-proxy comfyui-lease release --config /config/config.yaml --acknowledge
```

The verifier requires repeated empty `/queue` samples before `/free`, then repeated empty queue and
per-device `vram_free` threshold samples afterward. HTTP 200 alone never confirms release. Missing or
unsupported device evidence and timeouts return `state: unknown` and a non-zero exit. The standalone
command does not stop ComfyUI or wire itself into llama-swap.

### Restart and unknown-state recovery

When `admission_backends` is configured, the coordinator is wired into common owner-side backend
dispatch, including authorized peer inference/path forwarding. It starts in `unknown`, verifies release
before competing admission, assigns opaque lease IDs, and drains submitted HTTP requests before invoking the
queue/VRAM verifier. A successful first ComfyUI prompt response activates its lease; ambiguous starts
leave admission unknown. Competing requests reserve the released domain while being forwarded. This
process-local state is reset to unknown on proxy restart or config reload; it is not durable recovery.

With one `admission_backends` entry, startup recovery for model requests automatically checks that
backend's llama-swap `/running` endpoint. The proxy can resume admission without `/free` if two snapshots
show the same sole ready model (other than `comfyui_auto`) and the direct ComfyUI queue stays
empty across the configured samples between them. This is scheduler evidence, not proof of
VRAM ownership or protection against renders submitted outside the scheduler. An inconclusive
response or multiple admission backends falls back to the full release verifier. An active or
ambiguous ComfyUI handoff still requires the normal release checks.

An explicit ComfyUI prompt or the llama-swap UI's `GET /upstream/comfyui_auto/` can acquire the
initial lease without checking free VRAM first. These requests still go to llama-swap so it can
evict a resident model before forwarding to ComfyUI. This does not reopen admission after an
ambiguous `/free` or a failed scheduler handoff. Keep `/comfyui` pointed at the scheduler,
not at the direct ComfyUI origin, for this GPU-sharing setup.
