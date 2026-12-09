# Tchap upstream sync, 2026-12-07

This branch reconstructs the Tchap changes on top of Element's current `main`.
It does not replay the fork's merge commits or replace upstream dependency files
with older copies.

- Source: `origin/tchap` at `638c926` (also the same tree as the previous working
  branch, `fix/container-cves-python314` at `ec4945d`).
- Base: `upstream/main` at `f18f9c6817fcba9766275d0b83d8dff8f25563a6`, after
  the 1.6.0 release.
- Upstream: <https://github.com/element-hq/matrix-content-scanner-python>.

## Review of fork-only commits

All 13 non-merge commits returned by
`git log --reverse --no-merges upstream/main..origin/tchap` were reviewed.
`git cherry` marks all of them as different patches, so their final behavior was
also compared with upstream before deciding whether to retain them.

The five fork-only merge commits were also checked using `git show
--remerge-diff`. The only manual resolutions were Docker login action selection
in `44d9f3a` and retaining the Buildx setup in `a7bfbfd`. Both are covered by
the retained GHCR configuration and upstream's current action setup. There are
no additional changes to replay from those resolutions.

| Original commit | Purpose | Decision |
| --- | --- | --- |
| `f827ca9` | Publish the Tchap container | Retain the `tchap` branch trigger, GHCR image name and login, and package write permission. Keep permissions scoped to the build job as in upstream. |
| `d67eae8` | Return media repository rate limits as HTTP 429 | Retain the error constant, API documentation and tests, with the final forwarding behavior from `e39260c`. Upstream still converts these responses to HTTP 502. |
| `607ce7a` | Fix image tags and manual builds | Retain the required manual `image_tag`, `latest` on `tchap`, and Git tag publication. Disable automatic `latest` tagging using upstream's `flavor` configuration. |
| `2a9c711` | Pin metadata-action to v6.2.0 | Do not restore the older action. Keep upstream's pinned revision `8e671d84a3bd81afdfc4fdbb96a42b07c2a80934`. |
| `e39260c` | Forward media repository errors | Retain the status and validated Matrix error fields, including the fallback for malformed errors. Preserve upstream's authentication errors and legacy 404 / `M_UNRECOGNIZED` retry behavior. |
| `3a593f4` | Remove trailing whitespace | Included in the retained forwarding code. |
| `aafe2f4` | Add ARM64 builds and QEMU | Already covered by upstream `ebd3a7e` and `7df2d0d`; retain upstream's implementation. |
| `25cd073` | Add ARM64 builds, QEMU and Buildx | Already covered by upstream `ebd3a7e` and `7df2d0d`; do not duplicate the setup steps. |
| `1c547f4` | Pin Buildx | Superseded by upstream's pinned Buildx v4.4.1. Do not replay the intermediate incorrect hash. |
| `e279923` | Correct the Buildx hash | Superseded by upstream's newer pinned Buildx revision. |
| `2296a16` | Update Python and harden the container | Partially retain; see the breakdown below. |
| `34bb233` | Use upstream's `python:*-slim` images | Already matches upstream; no additional change. |
| `ec4945d` | Regenerate the Poetry lockfile | Regenerate from upstream with the retained dependency constraints. Do not copy the fork's older lockfile. |

### Breakdown of `2296a16`

| Change | Decision |
| --- | --- |
| Python 3.14 container | Already in upstream `ac8f08c`. |
| Minimum Python 3.11, Ruff target and Rust ABI | Already in upstream `ac8f08c`. Keep upstream's CI coverage of Python 3.11 and 3.15. |
| `aiohttp >=3.14.4` | Retain the minimum, even though upstream's lockfile already selects 3.14.5. |
| `idna >=3.15` | Retain. Upstream's lockfile still selects 3.8; the regenerated lock selects 3.21. All other locked package versions are unchanged. |
| Refresh base images (`pull: true`) | Retain in the image build workflow. |
| Upgrade OS packages, avoid recommended packages and use `libmagic1t64` | Retain in the runtime image. |
| Remove build tools from runtime | Upstream `5ed995b` removes the runtime `setuptools_rust` dependency, and `f18f9c6` removes `pip` plus its bundled `ensurepip` libraries. Keep these changes. Neither `setuptools` nor `wheel` is in the runtime lock dependencies, so the fork's additional uninstall step is unnecessary. |
| Add `setuptools-rust` to development dependencies | Not needed for the isolated build: it is already declared in `[build-system]`. |
| Full Poetry lock refresh | Keep upstream's lockfile and regenerate only for the retained constraints. |

## Previously upstreamed changes

The older fork branches are not additional changes to replay:

- Removing claimed/detected MIME type matching is already in upstream `0bffb9e`
  (#60). This also supersedes the older optional-check approach.
- Configurable header forwarding is already in upstream `cce628c` (#80).
- The old CI Python pin is superseded by upstream `ac8f08c`.
- `origin/tchap-update` has no non-merge commits missing from `origin/tchap`.

## Deployment configuration

Upstream `11e73f0` (#145) makes `download.base_homeserver_url` required and removes
per-origin downloads and `.well-known` discovery. Existing deployments must set
this URL to the homeserver used to fetch media. Keep this upstream behavior when
carrying the Tchap changes forward.

The container continues to use `/data/config.yaml`. The GHCR image remains
`ghcr.io/tchapgouv/matrix-content-scanner-python`, with AMD64 and ARM64 builds
and Cosign signing.

## Validation

Validated locally on Python 3.12 with the regenerated lockfile:

- Editable package installation, including compilation of the Rust extension.
- `python -m unittest discover tests`: 62 tests passed, including the retained
  downloader and HTTP tests for rate limits and error forwarding.
- `ruff check .` and `ruff format --check .`: passed with the locked Ruff 0.17.5.
- `mypy`: no issues in 35 source files.
- `poetry check --lock` and `python -m pip check`: passed. Poetry reports the
  existing upstream metadata deprecations.
- Parsed the workflow YAML and checked its triggers, GHCR destination, write
  permission, AMD64/ARM64 platforms, base image refresh and unchanged upstream
  action pins.
- Compared all locked package versions: only `idna` changed, from 3.8 to 3.21.
- `git diff --check`: passed.

Docker is unavailable on this machine, so the image build, multi-architecture
execution, registry publication and signing have not been tested locally.
Python 3.11 and 3.15 remain covered by upstream's CI configuration; the local
test run used Python 3.12.

## CI follow-up, 2026-12-09

Merge `55f4479` brought `tchap` into this branch. It reintroduced the
`setuptools-rust` development dependency without a matching lockfile entry or
content hash. In [run 48281113051](https://github.com/tchapgouv/matrix-content-scanner-python/actions/runs/48281113051),
the Python 3.11 and 3.15 test jobs passed, but both the style and type-check jobs
stopped at `poetry check --lock` during setup.

The follow-up keeps the development dependency and regenerates the lockfile
with Poetry 2.1.1, the version used by those jobs. It adds `setuptools-rust`,
`setuptools` and `semantic-version` to the development group only. No package
versions already present in the merge's lockfile are changed.

The merge also restored a second runtime `pip` invocation after upstream's
earlier step had already uninstalled `pip`. Remove that redundant step to
avoid a subsequent Docker build failure; keep upstream's `pip` and `ensurepip`
cleanup.

Validation: reproduced the lockfile failure with Poetry 2.1.1 before the fix;
its `poetry check --lock` and `poetry install` pass afterward. Ruff, mypy,
all 62 tests and `pip check` pass locally on Python 3.12. The Docker dependency
export succeeds with Poetry 1.8.3, and excludes the development tools.
The full Docker build and a new GitHub Actions run remain unverified locally.

## Future syncs

1. Start with a clean worktree and fetch both remotes. Record the exact source
   and upstream commit IDs.
2. Create a new branch from `upstream/main`, preserving the existing Tchap branch.
3. Review each Tchap commit against upstream's current code and tests. Use
   `git cherry` only as a patch-equivalence check: different patches can implement
   the same behavior.
4. Reapply only the remaining behavior, grouped into media error handling,
   container publication, and dependency/container hardening. Preserve upstream
   action pins, release versions, configuration changes and dependency updates.
5. Regenerate the Poetry lockfile without a general dependency update. Inspect
   the package version changes before committing it.
6. Run the tests, Ruff checks, type checks and lockfile validation. Build the
   container for both architectures when Docker is available.
7. Update this audit with the decisions and validation results before publishing
   the new branch.
