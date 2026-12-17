# xescure/ci

Pin by commit.

| | for |
|---|---|
| `nix-image.yml`, `pr-images.yml` | services: flake checks, then nix2container images pushed to GHCR |
| `nix-packages.yml` | files to release, such as binaries: flake checks, then flake packages built and tested on other runners |
| `release-images`, `tag-images`, `prod-branch` | releasing a service's images |
| `release-packages` | releasing package files on the tag's GitHub release |
| `nix-setup` | checkout, Nix and its cache, the flake checks: what both workflows share |

## `nix-image.yml`

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
  push:
    branches: [main]
  schedule:
    - cron: "17 4 * * 1"   # the Nix cache expires after 7 days unused

# A merged pull request's closed run has the base branch as its ref.
concurrency:
  group: ci-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  build:
    if: github.event.action != 'closed'
    permissions:
      contents: read
      packages: write
      actions: write
    uses: xescure/ci/.github/workflows/nix-image.yml@<sha>
    with:
      checks: lint typecheck
      images: image
      lockfiles: package-lock.json
      integration: ""
      bwrap: false

  pr-images:
    if: github.event.action == 'closed'
    permissions:
      contents: read
      packages: write
    uses: xescure/ci/.github/workflows/pr-images.yml@<sha>
    with:
      images: image
```

| Event | Tags |
|---|---|
| push to the default branch | `sha-<commit>`, `main` |
| pull request from this repository | `pr-<n>`, `pr-<n>-<head sha7>` |
| `v*` release | `v<version>`, `latest`, and the `prod` branch |

The Nix cache is saved from the default branch only, on every run, replacing
that branch's older caches (hence `actions: write`). Checks and images are GC
roots and keep what built them, so a run whose lockfiles did not change
restores its builds instead of redoing them.

Set artifact retention to 400 days so old commits stay releasable.

`submodules: true` checks out the submodules. A private one needs a read-only deploy key on it, passed as a secret:

```yaml
    with:
      submodules: true
    secrets:
      submodule-key: ${{ secrets.SUBMODULE_DEPLOY_KEY }}
```

## `nix-packages.yml`

```yaml
jobs:
  build:
    permissions:
      contents: read
      actions: write
    uses: xescure/ci/.github/workflows/nix-packages.yml@<sha>
    with:
      checks: test lint
      lockfiles: Cargo.lock
      packages: release-x86_64-linux release-x86_64-windows release-aarch64-darwin:macos-latest
      package-tests: >-
        [{"name": "windows", "runs-on": "windows-latest",
          "run": "release-x86_64-windows/tool-x86_64-windows.exe --version"}]
```

A package is a flake package whose output is the files to release, built on
ubuntu-latest unless its entry names a runner. The checks run on ubuntu-latest.
Each runner's packages become a `packages-<n>` artifact (400 days on the
default branch, 7 elsewhere). Each package test runs its command in bash (Git
Bash on Windows) in a directory holding every package, one directory per
package, with file modes kept.

The workflows pin `nix-setup` by commit, since a reusable workflow's `./` is
its caller's checkout: a change to `nix-setup` lands first, then the pin.

## Releases

```yaml
on:
  push:
    tags: ["v*"]

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      actions: read
      packages: write
    steps:
      - uses: actions/checkout@<sha>
        with:
          persist-credentials: false
      - uses: cachix/install-nix-action@<sha>
      - id: release
        uses: xescure/ci/.github/actions/release-images@<sha>
        with:
          test-job: deploy-test   # "" when there is no deploy to test
      - uses: xescure/ci/.github/actions/tag-images@<sha>
        with:
          images: ${{ steps.release.outputs.images }}
          tags: ${{ github.ref_name }} latest
      - uses: xescure/ci/.github/actions/prod-branch@<sha>
        with:
          commit: ${{ steps.release.outputs.commit }}
      - run: deploy prod "${{ fromJSON(steps.release.outputs.images)['image'] }}"
```

A tag pushed right after its commit waits for that commit's CI run (up to
`wait-minutes`, 60 by default) instead of failing.

The release publishes before the project's own deploy, which is one consumer
among others. Rolling back means re-running an older release's run. Without images, keep
`release-images` and `prod-branch`.

## Releasing packages

```yaml
on:
  push:
    tags: ["v*"]

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      actions: read
    steps:
      - uses: xescure/ci/.github/actions/release-packages@<sha>
        with:
          packages: release-x86_64-linux release-x86_64-windows
```

The files come from the tagged commit's successful `ci.yml` push run on the
default branch, which built and tested them; nothing is rebuilt, and a run
whose artifacts are for another commit is refused. They go on the tag's GitHub
release with their `SHA256SUMS`, which is created if missing. A tag pushed
right after its commit waits for that run, as with `release-images`.

`test` runs a bash command before anything is attached; if it fails, nothing
is released. It is for checks that belong to the moment of release rather than
to the build, such as testing the binaries on current real-world input. It runs
in a copy of the collected files, without the token, with the commit checked
out at `$GITHUB_WORKSPACE`:

```yaml
      - uses: xescure/ci/.github/actions/release-packages@<sha>
        with:
          packages: release-x86_64-linux release-x86_64-windows
          test: sh "$GITHUB_WORKSPACE/tests/release.sh" ./tool-x86_64-linux
```

With `release: ""` it collects and tests the files of the default branch's
newest commit without releasing them: a manually triggered workflow runs the
same test on demand.

## Renovate

```json
{ "extends": ["local>xescure/ci"] }
```

Pins of `xescure/ci` follow `main` with or without a `# main` comment; the
github-actions manager skips a bare commit, so the preset matches those itself.
