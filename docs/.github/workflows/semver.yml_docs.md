# Documentation: .github/workflows/semver.yml
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 401 bytes

## Metadata

- **Path**: `.github/workflows/semver.yml`
- **Extension**: `.yml`
- **Lines**: 21
- **Characters**: 401

## Original Source

```yml
name: Semver Check
on:
  pull_request:
    types:
      - opened
      - reopened
      - synchronize
      - ready_for_review
    branches: [main]

jobs:
  semver:
    # skip draft PRs
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0
    - name: Check Semver
      run: ./scripts/semver-check.sh
```

## Overview

YAML configuration file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

