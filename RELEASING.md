# Releasing the FA template

This repository remains at its original remote. `production` is the only
canonical Production branch. It is a source template and is not deployed by
Kubernetes or Argo CD; consumers clone a selected Git tag.

For a release, update `package.json` and `package-lock.json` to the same stable
SemVer, move relevant entries from Unreleased to
`## [X.Y.Z] - YYYY-MM-DD`, merge to `production`, then push tag `vX.Y.Z`.
GitHub-hosted Actions run typecheck/build and create the GitHub Release. The
workflow uses no private registry, cluster, runner, or organization secrets.
