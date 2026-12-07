# Contributing

## Contributor checks

Before opening a pull request, run the relevant local checks. [CI](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/.github/workflows/ci.yml) also runs a secret scan and builds the container image.

- **Format** edited Go files with `gofmt -l` and verify no output remains.
- **Vet**: `go vet ./...`
- **Test with coverage**: `go test -coverprofile=coverage.out ./...`
- **Race detector**: `go test -race ./...`
- **Benchmark UI tests**: `node --test internal/proxy/benchmark_ui/*.test.cjs` (Node.js 22).
- **Secret scan**: [gitleaks](https://github.com/gitleaks/gitleaks-action) runs automatically; no hardcoded credentials or test fixtures with real secrets.
- **Container build**: CI builds the image (no push). Verify locally with `docker buildx build --platform linux/amd64 .` if you changed the `Dockerfile` or build dependencies.

### Code conventions

- Keep request handling bounded (timeouts, size limits, concurrency caps).
- Add tests near the code they cover. See `internal/proxy/server_test.go` for routing tests and `internal/config/config_test.go` for config validation tests.
- Keep credentials and inference content out of diagnostic output.
- Update `config.example.yaml` and [CHANGELOG.md](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/CHANGELOG.md) when public behavior changes.
- Follow [AGENTS.md](https://github.com/JakeRoxs/llama-catalog-proxy/blob/main/AGENTS.md): keep changes in this repository, use supported upstream APIs as they are, and represent unavailable request identity or lifecycle evidence as unsupported/unknown.

## Container image publishing

Publishing is not a contributor prerequisite and is not triggered by pull requests.

### Staging from `main`

Pushes to `main` that change container build inputs publish a `staging` image in the same GHCR
package. This includes Go source and dependencies, embedded web assets, container build files,
and the publishing workflow itself. README-only changes and changes limited to Go or browser unit
tests do not trigger staging. Staging builds do not update `latest` or versioned release tags and
do not deploy the image anywhere.

Use `staging` to follow staging builds or `staging-sha-<short-sha>` to select a specific commit.
The proxy reports a version such as `0.0.0-staging.sha1a2b3c4` for these builds.

To try the staging image with the standard Compose file:

```sh
LLAMA_CATALOG_PROXY_TAG=staging docker compose pull
LLAMA_CATALOG_PROXY_TAG=staging docker compose up -d
```

### Automatic publish (tag-triggered)

Maintainers can push a `v`-prefixed semantic-version tag (`v0.1.0`, `v1.2.3-rc1`) to trigger the [publish workflow](https://github.com/JakeRoxs/llama-catalog-proxy/actions/workflows/release.yml). The workflow:

1. Validates the tag as a semantic version.
2. Checks out the tagged ref.
3. Builds multi-arch images (`linux/amd64`, `linux/arm64`) and pushes to `ghcr.io/jakeroxs/llama-catalog-proxy`.
4. Applies these tags: `x.y.z`, `x.y` (major.minor), `sha-<7-char>`, and `latest` (non-prerelease only).
5. Generates an SBOM, provenance attestation, and registry attestation.

The workflow does **not** create a GitHub Release or attach source archives.

### Manual publish (workflow_dispatch)

In Actions, open **Publish container image** and choose **Run workflow**.
Select the source branch or ref and enter a version such as `0.3.0` or `v0.3.0`.
The workflow builds that ref and publishes the image without requiring or creating a Git tag.
The same image tags and attestations apply.
