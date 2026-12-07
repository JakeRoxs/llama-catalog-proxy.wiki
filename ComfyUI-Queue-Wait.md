# Wait for the queue before forwarding inference

[Operator guide](Home) / [ComfyUI](ComfyUI)

## Wait for the queue

`comfyui_wait_timeout` optionally prevents recognized inference requests routed to the same backend
endpoint as `/comfyui` from reaching that backend while ComfyUI has queued or running jobs. Requests
routed to other backend endpoints are not delayed. It polls the configured `/comfyui` backend's
`GET /comfyui/queue` and returns HTTP 504 rather than forwarding when the timeout expires. A queue
query failure returns HTTP 502 (fail-closed). The option requires `path_routes: /comfyui` and is
disabled when omitted or set to `0`. It does not delay ComfyUI requests or non-inference requests,
and only coordinates submissions that pass through this proxy; direct ComfyUI submissions are
visible while present in its queue but cannot be tracked during the brief submission/queue update
race. Clients must retry a 504 after the render completes.
