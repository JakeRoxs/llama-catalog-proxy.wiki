# ComfyUI setup

[Operator guide](Home)

Choose how requests reach ComfyUI, then decide whether this proxy should coordinate shared GPU access. Admission is not a host-wide GPU lock.

## Choose a task

- <a name="comfyui-integration"></a>[Route `/comfyui` through llama-swap](ComfyUI-Routing)
- <a name="direct-service-routes"></a>[Forward selected requests directly to ComfyUI](ComfyUI-Routing#direct-service-routes)
- <a name="gpu-admission-and-release"></a>[Configure GPU admission and release checks](ComfyUI-GPU-Admission)
- [Look up the test-only lease transport](ComfyUI-Lease-Transport)
- <a name="wait-for-the-queue"></a>[Wait for the queue before forwarding inference](ComfyUI-Queue-Wait)
