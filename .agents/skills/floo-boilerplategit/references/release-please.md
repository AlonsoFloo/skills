# Release Please Reference Template

**Skip Release Please when Vercel deploys the repository.** Vercel publishes every push to `main`, so there is no release to manage: add no config, manifest, workflow or README version badge, and remove them if they exist.

## `release-please-config.json`

Adapt the type of release with the current repo needs

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "plugins": [
    {
      "type": "sentence-case"
    }
  ],
  "include-commit-authors": true,
  "packages": {
    ".": {
      "release-type": "simple",
      "extra-files": [
        {
          "type": "generic",
          "path": "README.md"
        }
      ]
    }
  }
}
```

## `.release-please-manifest.json`

```json
{
  ".": "1.0.0"
}
```

## `.github/workflows/release-please.yml`

```yaml
name: Release Please

on:
  push:
    branches:
      - main

concurrency:
  group: apm-audit-main-${{ github.workflow }}
  cancel-in-progress: true

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@45996ed1f6d02564a971a2fa1b5860e934307cf7 # v5.0.0
        with:
          token: ${{ secrets.RELEASE_PLEASE_TOKEN || secrets.GITHUB_TOKEN }}
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json
```
