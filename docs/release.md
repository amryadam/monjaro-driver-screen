# Releases

SemVer versioning and owner-only tagging.

## Versioning

`monjaro-driver-screen` uses Semantic Versioning tags of the form `vMAJOR.MINOR.PATCH`, plus optional pre-release suffixes (`vX.Y.Z-rc.N`).
Early releases increment the patch component (`v0.0.1`, `v0.0.2`, ...) until the repository owner raises the minor or major version.

- **Owner-only tagging:** agents never create, move, delete, or push `v*` tags (`scripts/guard` blocks all of those).
- **Immutable tags:** once published, a `v*` tag never moves to another commit.
- **No bootstrap release:** the initial repository bootstrap commit cannot be tagged for release.

### Tagging a standard release (`dev -> main`)

After a `dev -> main` pull request is merged on GitHub, the owner explicitly tags `origin/main` (never bare `HEAD`, which is normally `dev`):

```bash
git fetch origin
git tag v0.0.N origin/main
git push origin v0.0.N
```

### Tagging a hotfix release (`hotfix/* -> main`)

After a `hotfix/* -> main` pull request is merged, the owner tags the **last commit of the hotfix branch** (`origin/main^2` right after merge, or the merged PR's head SHA) — never `main` itself, so unreleased commits already on `main` are not shipped accidentally:

```bash
git fetch origin
git tag v0.0.N <hotfix-head-sha>
git push origin v0.0.N
```

Then back-merge `origin/main` into `dev` with `--no-ff` as documented in [docs/development.md](development.md).

## Building the app

No workflow builds or publishes the app yet.
