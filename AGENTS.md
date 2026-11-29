# AGENTS.md

Guidance for coding agents working in this repository.

## What this repo is

A thin packaging repo: it builds and publishes a Docker image for
[pinact](https://github.com/suzuki-shunsuke/pinact) (a tool that pins GitHub Actions to commit SHAs)
to `ghcr.io/toshy/docker-pinact`.

There is **no application source code here** — only a `Dockerfile`, a bake definition, a `Taskfile`,
and CI workflows. Changes are almost always to the build, the release automation, or the docs.

## Layout

| Path | Purpose |
| --- | --- |
| `Dockerfile` | Two-stage build: `golang` builder runs `go install`, output copied into `gcr.io/distroless/static-debian13:nonroot`. |
| `docker-bake.hcl` | Bake targets: `image` (base), `image-local` (default, `type=docker`), `image-all` (multi-platform: `linux/amd64`, `linux/arm64`). |
| `Taskfile.yml` | Local dev entrypoints (`task build`, `task pinact`, lint tasks, `task git:hooks`). |
| `.githooks/pre-commit` | Runs actionlint, zizmor and pinact on staged workflow files; hadolint on a staged `Dockerfile`. Install via `task git:hooks`. |
| `.github/workflows/release.yml` | Weekly + manual release: detect latest upstream pinact tag → build per-platform → push manifest → smoke test → bump the default version on `main`. |
| `.github/workflows/{actionlint,hadolint,zizmor}.yml` | Lint on push/PR to `main`. |
| `.github/workflows/pinact.yml` | Verifies actions in this repo are SHA-pinned (`fix: "false"`). |
| `.github/workflows/security.yml` | Weekly Trivy scan of the published image (`CRITICAL` threshold). |
| `zizmor.yml` | Zizmor config: all `uses:` must be hash-pinned; Dependabot cooldown 3 days. |

## Version handling (most important invariant)

The upstream pinact version is a **build argument**, not a pinned module path.

- The Go module path carries a major-version suffix (`github.com/suzuki-shunsuke/pinact/v5` for
  `v5.x.y`). The `Dockerfile` derives this suffix from `APPLICATION_VERSION` at build time —
  **never hardcode `/vN` again**, or the next upstream major release breaks the scheduled release
  job. Only pinact v4+ is supported, so the suffix is always present (v0/v1 would need it omitted).
- The builder uses `GOTOOLCHAIN=auto` so a bump of upstream's `go` directive doesn't hard-fail the
  build on an older `golang:` base image.
- `release.yml` resolves the newest upstream tag at runtime and passes it via
  `*.args.APPLICATION_VERSION`, so published images never depend on the `ARG` default.

`ARG APPLICATION_VERSION` in the `Dockerfile` is the **single source of truth for local builds**:
`task build`, `task pinact` and a bare `docker buildx bake` all use it. The `Taskfile.yml`
deliberately does not pass its own version — don't add one back. The `README.md` build example
(`docker buildx bake --set *.args.APPLICATION_VERSION=...`) mirrors the default.

Both are kept current by the **`bump` job in `release.yml`**, not by a separate tool. After a new
image has been built, pushed and smoke-tested, it rewrites both lines and pushes a commit straight
to `main` as `github-actions[bot]`. It only does so when:

- the run is on `main`;
- the version is a stable `X.Y.Z` (no pre-release suffix);
- the version is newer than the current default (`sort -V`), so a manual `FORCE` rebuild of an
  older version never downgrades it.

The job fails loudly if either file no longer matches its pattern, so keep the
`ARG APPLICATION_VERSION=X.Y.Z` line and the README example in that shape. There is no Renovate or
updatecli for pinact; don't reintroduce a separate version-detection tool — it would lag behind the
release job and could read a different upstream source (`release.yml` scrapes the *tags* page).
Base images such as `FROM golang:1.27` are handled by Dependabot (which also ignores
`semver-patch` for docker).

## Commands

Requires Docker and [Task](https://taskfile.dev). Run everything from the repo root.

```shell
task build                       # build docker-pinact:local at the Dockerfile's default version
task pinact -- run --diff        # run the built image against this repo (builds it if missing)
task hadolint                    # lint Dockerfile
task actionlint                  # lint workflows
task zizmor                      # security-audit workflows
```

Build a specific version directly:

```shell
docker buildx bake --set '*.args.APPLICATION_VERSION=5.0.2'
```

Always verify a `Dockerfile` change by actually building it, then smoke-testing the binary
(`docker run --rm docker-pinact:local run --diff`). A build that resolves the module is not proof
the image works.

## Conventions

- **Pin every action by full commit SHA** with a trailing `# vX.Y.Z` comment. Zizmor enforces
  `hash-pin` for all `uses:`, and the pinact workflow fails otherwise.
- **`persist-credentials: false`** on every `actions/checkout` step. A job that must push (the
  release `bump` job) passes `GITHUB_TOKEN` via `env:` and sets the same `http.extraheader` that
  checkout would persist, but through `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_0`/`GIT_CONFIG_VALUE_0`
  environment variables — never put the token in a URL, in argv, or in `.git/config`.
- **Never interpolate `${{ ... }}` directly inside `run:` blocks.** Pass values through `env:` and
  reference them as shell variables (`"$MY_VAR"`) — this repo consistently does so to avoid
  template-injection findings.
- Runners use `ubuntu-latest`. The arm leg of the release build matrix uses `ubuntu-26.04-arm`,
  because GitHub has no `ubuntu-latest-arm` label — bump it whenever `ubuntu-latest` moves to a
  newer Ubuntu release (see the `actions/runner-images` README) so both platforms build on the same
  OS.
- **Keep local linter pins in sync with CI.** `Taskfile.yml` and `.githooks/pre-commit` pin tool
  images by tag, while the lint workflows use the actions' bundled versions. When Dependabot bumps
  `hadolint/hadolint-action`, bump `HADOLINT_IMAGE` (and the hook) to the same hadolint version —
  otherwise local checks pass and CI fails (e.g. DL3066 exists in 2.15.x but not 2.14.0).
- `USER` must use the **numeric** distroless `nonroot` id (`65532:65532`), not the name (DL3066).
- Job-level `permissions:` are declared explicitly and kept minimal.
- pinact CLI flags: since pinact v5 (cobra), long flags **require two dashes** (`--diff`, not
  `-diff`). Short flags (`-c`, `-u`, `-m`, `-i`, `-e`) are unchanged.
- Commit messages in history use short prefixes like `[ci] ...`, `[dev] ...`, or a plain imperative
  summary.
- There is no `.gitignore`; don't leave scratch files (logs, notes) in the working tree.

## Release flow

`release.yml` runs weekly (Sun 02:00 UTC) or via `workflow_dispatch` (optional
`APPLICATION_VERSION` and `FORCE` inputs):

1. **check** — scrape latest upstream pinact tag, skip if that tag already exists on GHCR (unless
   `FORCE=true`).
2. **prepare** — derive the platform matrix from `bake image-all --print`, generate the
   docker/metadata bake file, upload it as an artifact.
3. **build** — matrix build per platform, push by digest.
4. **merge** — assemble and push the manifest list, tagged `latest` and the version.
5. **test** — pull the published tag and run `run --diff` against this repo.
6. **bump** — on `main` only, update the `Dockerfile` default and the README example to the
   released version and push the commit (see *Version handling*). The only job with
   `contents: write`. Pushes made with `GITHUB_TOKEN` don't trigger other workflows, so the lint
   workflows don't run on that commit.

Changes to any stage must keep the artifact names (`bake-meta`, `digests-<platform-pair>`) in sync
between jobs.
