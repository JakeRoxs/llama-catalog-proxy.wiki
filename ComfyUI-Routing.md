# Route `/comfyui` through llama-swap

[Operator guide](Home) / [ComfyUI](ComfyUI)

## ComfyUI integration

When the GPU backend is llama-swap, the `/comfyui` example forwards the path unchanged, including
query strings, encoded path segments, backend credentials, and WebSocket upgrades. That optional
llama-swap configuration can define the reserved local model ID `comfyui_auto`; llama-swap then owns
the redirect, cold-start restrictions, path stripping, and ComfyUI compatibility settings.

## Direct service routes

An owner may optionally configure `peer.comfyui_result_read` with the persistent ComfyUI service
origin, separate from the llama-swap backend used by `path_routes: /comfyui`:

```yaml
peer:
  comfyui_result_read:
    url: http://comfyui:8188
    image_upload_max_bytes: 16777216 # optional; default 16 MiB, maximum 64 MiB
    # api_key: keep-owner-credential-in-protected-config
  exposed_path_routes:
    comfyui: /comfyui
```

When enabled, local and authorized peer bodyless `GET` requests for `/comfyui/history`,
`/comfyui/history/<prompt_id>`, and `/comfyui/view` with an output `filename` are served directly by
that owner-configured persistent service. Status reads for `/comfyui/prompt`, `/comfyui/queue`, and
`/comfyui/system_stats` also bypass llama-swap, with no query parameters allowed. Their core `/api`
aliases (for example `/comfyui/api/queue` and `/comfyui/api/history`) are supported, as are
`/comfyui/api/jobs` and `/comfyui/api/jobs/<id>` with bounded, validated listing filters. These handlers
were verified against installed ComfyUI source; there is no core `/health` handler in that snapshot.
System stats indicate server responsiveness and device metrics, not GPU-lease readiness.

The same target serves the UI root (`/comfyui/`, with a redirect from `/comfyui`) and `index.html`
directly when the persistent origin responds to a lightweight queue probe. If the origin is stopped or
unavailable, the root falls back through the scheduler to start the service. The target also serves
`favicon.ico`, `user.css`, `materialdesignicons.min.css`, and supported static file types under
`assets/`, `scripts/`, `extensions/`, `locales/`, `fonts/`, and `templates/` directly. Named GET metadata
routes (`features`, `extensions`, `embeddings`, `models`, `models/<folder>`, `object_info`,
`object_info/<node>`, `users`, `settings`, `settings/<id>`, `workflow_templates`) and core `/api` aliases bypass
llama-swap too. Asset queries accept only bounded `v`/`t` cache keys; metadata queries are disallowed.
The installed `object_info` handler invokes plugin metadata methods, so custom nodes must be trusted;
this is not a guarantee that arbitrary plugin code cannot touch a GPU.

Saved-workflow reads use named GET `userdata`/`v2/userdata` listing routes and `userdata/<file>` for
canonical relative JSON/CSS filenames. Listing queries accept only validated directories and the
installed boolean listing options. Single-encoded nested workflow filenames are preserved for the
upstream router; traversal and double-encoded paths are rejected. These requests use the configured
owner-side backend identity, not an authenticated per-browser identity: incoming `Comfy-User`, cookies,
and authorization are not passed through. Configure any owner `Comfy-User` header in protected backend
headers. This does not implement ComfyUI multi-user account switching or end-user isolation.

Settings saves (`POST /comfyui/settings` and `/settings/<id>`) and their `/api` aliases also route
directly with a 1 MiB JSON-body limit. Whole-settings saves require a JSON object; one-setting saves
accept any valid JSON value. Workflow saves use `POST /comfyui/userdata/<file>` (or its `/api` alias)
with a 4 MiB JSON-body limit, restricted to `workflows/*.json` (including nested folders),
`comfy.templates.json`, and `comfy.keybindings.json`. Nested filenames must be URL-encoded as one route
parameter, such as `workflows%2Fexample.json`; unencoded move paths and traversal are rejected.
Only boolean `overwrite`/`full_info` query options are accepted for file saves. JSON, plain-text JSON,
and missing content types are supported to match the installed frontend; UTF-8 JSON is validated and
forwarded with the correct content type. Saves retain owner identity and peer path authorization,
never fall back to llama-swap, and are not automatically retried after errors. After a timeout,
read back the setting/file to determine its state before retrying; a write may already have completed.

GET `/comfyui/ws` (and `/comfyui/api/ws`) supports a validated WebSocket upgrade and optional bounded
`clientId`. The installed handler negotiates feature flags and reports progress, not generation.
Upgrades retain handshake headers but not caller credentials. Owner-side frontend requests, result
reads, and WebSockets have separate bounded concurrency pools; peer path-service limits still apply.
Unavailable UI requests do not fall back to llama-swap. This is an explicit core-route allowlist,
not a catch-all for custom-node APIs, account changes, arbitrary file writes, deletes, or moves;
full browser compatibility with installed plugins still requires deployment verification.

Input-image `POST /comfyui/upload/image` and `/comfyui/api/upload/image` also bypass llama-swap
automatically when this target is configured; no separate upload enable flag is required. Multipart
bodies are fully size-bounded and validated before forwarding, with no temporary files. They must
contain exactly one image file with a supported image extension/signature and may include `type=input`,
a canonical relative `subfolder`, and `overwrite=true|false|1|0`. Output/temp destinations, unknown or
duplicate fields, traversal filenames, encoded separators, and query parameters are rejected. The
size limit includes multipart overhead. Actual image decoding remains ComfyUI's responsibility.

The proxy rejects unsupported queries and non-output result-file types; caller `Authorization`/cookies
are not forwarded, while only owner-configured backend credentials may be applied. Peer reads and
uploads still require the existing `comfyui` `path_access`
grant. Generation `POST /prompt` (including its `/api` alias), queue mutations, and other
non-allowlisted paths continue through the configured
`/comfyui` llama-swap path route, so result reads neither acquire a GPU lease nor bypass scheduling
for GPU-using operations. Peer requests using ComfyUI `blake3:` filenames are denied until their
multi-user identity behavior is verified; owner-local requests may use them. This setting does not
keep the ComfyUI process/container alive, unload its models, release GPU memory, or verify `/free`.
History remains in-memory and is lost on a real ComfyUI restart; interrupted jobs are not represented
as successfully completed. This setting only provides result routing when the configured persistent
service is already running.
