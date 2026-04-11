# action-update-major-tag

Reusable GitHub workflow that updates the major tag to point at the latest strict semantic version tag.

When a repository publishes a tag such as `v1.2.3`, this workflow force-moves `v1` to the same commit. That keeps consumer workflows on a stable major reference while still allowing patch and minor releases.

## Usage

Create a workflow in your repository that runs on semantic version tag pushes and calls this reusable workflow:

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

## Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `git_user_name` | no | `github-actions[bot]` | Git author name used when updating the major tag. |
| `git_user_email` | no | `github-actions[bot]@users.noreply.github.com` | Git author email used when updating the major tag. |

## Outputs

| Name | Description |
| --- | --- |
| `is_semver` | `true` when the triggering ref matches strict `vX.Y.Z` semantic versioning. |
| `major_tag` | The computed major tag such as `v1`. Empty when the trigger is not a strict semantic version tag. |

## Documentation

- [Detailed usage guide](docs/usage.md)
- [Release and versioning guide](docs/releasing.md)
- [Changelog](CHANGELOG.md)
