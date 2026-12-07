# ComfyUI setup

[Operator guide](Home)

Choose how requests reach ComfyUI, then decide whether this proxy should coordinate shared GPU access. Admission is not a host-wide GPU lock.

## Choose a task

- <a name="comfyui-integration"></a>[Route `/comfyui` through llama-swap](ComfyUI-Routing)
- <a name="direct-service-routes"></a>[Forward selected requests directly to ComfyUI](ComfyUI-Routing#direct-service-routes)
- <a name="gpu-admission-and-release"></a>[Configure GPU admission and release checks](ComfyUI-GPU-Admission)
- [Look up the test-only lease transport](ComfyUI-Lease-Transport)
- <a name="wait-for-the-queue"></a>[Wait for the queue before forwarding inference](ComfyUI-Queue-Wait)
- [Manage a ComfyUI container](#comfyui-container-lifecycle-example)

## ComfyUI container lifecycle example

[`examples/dockercomfy.py`](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/examples/dockercomfy.py)
is a standalone Python 3.10+ example with no third-party dependencies. It
manages an existing container; it does not create one and is not required by
llama-catalog-proxy. Run these commands from the repository root.

| Command | Required environment | Behavior |
| --- | --- | --- |
| `python3 examples/dockercomfy.py start CONTAINER` | `DOCKER_API_HOST`, `DOCKER_API_PORT` | Starts the named container if needed and stays in the foreground to follow its logs. Ending the helper does not stop the container. |
| `python3 examples/dockercomfy.py stop CONTAINER [TIMEOUT]` | `DOCKER_API_HOST`, `DOCKER_API_PORT` | Stops the named container. This can interrupt active jobs. |
| `python3 examples/dockercomfy.py unload [CONTAINER [TIMEOUT]]` | `COMFYUI_API_URL` | Waits for consecutive empty queue observations, then requests model and memory unload without stopping ComfyUI. The optional container name is accepted for compatibility; the URL selects the target. |
| `python3 examples/dockercomfy.py unload-watcher CONTAINER PID MIN_FREE_VRAM_BYTES [TIMEOUT]` | `COMFYUI_API_URL` | Requests unload and ends the named container's watcher only after verifying the configured free-VRAM threshold. It leaves the container running. |

Replace `CONTAINER` with the name or ID of your container. Set the Docker host
and port explicitly; the helper expects a trusted Docker API endpoint over HTTP.
Prefer a restricted endpoint that permits only the needed container inspection,
log, start, and stop operations. Do not expose the Docker API publicly or enable
an unauthenticated Docker listener to run this example.

Set `COMFYUI_API_URL` to the trusted ComfyUI HTTP(S) origin without credentials,
a route prefix, or query parameters. The URL must point to the service for the
container you intend to manage; the helper does not match the URL to the Docker
container. If the endpoint requires authentication, inject `COMFYUI_API_KEY`
at runtime, not in the script or a tracked config. The helper sends it only
over HTTPS, as `Authorization: Bearer …` by default. Set
`COMFYUI_API_KEY_HEADER=X-API-Key` if the endpoint expects that header instead.

### Verifying GPU memory before handoff

ComfyUI's `/free` request is asynchronous. To check available memory afterward,
pass `--min-free-vram-bytes BYTES` to `unload`, or supply the required threshold
to `unload-watcher`. Both wait for consecutive idle observations at or above the
threshold. If ComfyUI reports multiple GPUs, use `--gpu-index INDEX` to select
the device by its `/system_stats` index. Choose a threshold for your workload;
the example does not assume a GPU vendor, index, or capacity.

Use a positional `TIMEOUT` or `--timeout SECONDS`, not both. The default time
budget is 8 seconds for either unload command; Docker's default shutdown grace
period in this helper is 30 seconds. Queue and VRAM checks are observations,
not a lock against new submissions or a reservation of GPU memory.

### llama-swap command example

Add these command fields to your existing ComfyUI model entry in llama-swap:

```yaml
cmd: "python3 /path/in/llama-swap/dockercomfy.py start CONTAINER"
cmdStop: "python3 /path/in/llama-swap/dockercomfy.py unload-watcher CONTAINER ${PID} MIN_FREE_VRAM_BYTES TIMEOUT_SECONDS"
```

Replace the script path with its absolute path **inside llama-swap's runtime**,
and replace `CONTAINER` in both commands with the same container name or ID.
Replace `MIN_FREE_VRAM_BYTES` and `TIMEOUT_SECONDS` with integers appropriate for
your workload and shutdown budget. Leave `${PID}` unchanged; llama-swap
substitutes the PID of the process it started. Set the required environment
variables in llama-swap's runtime. Keep your model's existing routing and
health-check settings.

Run the helper directly rather than through a shell wrapper. `unload-watcher`
requires Linux with pidfd support and checks that both processes share a parent.
If verification fails, the helper does not signal the watcher. Use `stop` in
`cmdStop` only if you intend to shut down the container itself.
