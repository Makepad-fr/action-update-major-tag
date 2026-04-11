# Usage Guide

## What this workflow does

The reusable workflow expects to be called from a workflow that is triggered by pushing a semantic version tag such as `v1.2.3`.

When the tag matches strict semantic versioning:

- it checks out the caller repository with full history and tags
- computes the matching major tag such as `v1`
- force-updates that major tag to the same commit as the pushed release tag

If the triggering ref does not match strict `vX.Y.Z` semantic versioning, the workflow exits without changing any tags.

## Caller workflow example

```yaml
name: Update major tag on release

on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  contents: write

jobs:
  update-major-tag:
    uses: Makepad-fr/action-update-major-tag/.github/workflows/update-major-tag.yml@v1
```

## Example with custom git identity

```yaml
name: Update major tag on release

on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  contents: write

jobs:
  update-major-tag:
    uses: Makepad-fr/action-update-major-tag/.github/workflows/update-major-tag.yml@v1
    with:
      git_user_name: release-bot
      git_user_email: release-bot@example.com
```

## Requirements

- The caller repository must grant `contents: write`.
- The triggering event must provide `github.ref_name`, which is the normal behavior for tag push workflows.
- Release tags must use strict semantic versioning in the form `vX.Y.Z`.

## Notes

- Pre-release tags such as `v1.2.3-rc1` are intentionally ignored.
- The workflow updates only the matching major tag such as `v1`.
- Consumers should pin to `@v1` or a full version tag such as `@v1.0.0`.
