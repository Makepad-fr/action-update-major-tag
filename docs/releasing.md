# Releasing

This repository is intended to be consumed through version tags such as `v1`.

## Release process

1. Update [CHANGELOG.md](../CHANGELOG.md).
2. Commit the release changes to `main`.
3. Create and push a semantic version tag:

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin main --follow-tags
```

## Repository self-update

This repository also includes a small wrapper workflow that runs on its own semantic version tag pushes and calls the reusable workflow locally. That keeps the repository's `v1` tag aligned with the latest `v1.x.y` release.
