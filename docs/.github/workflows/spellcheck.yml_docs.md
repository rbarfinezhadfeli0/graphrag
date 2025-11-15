# Documentation: .github/workflows/spellcheck.yml
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 405 bytes

## Metadata

- **Path**: `.github/workflows/spellcheck.yml`
- **Extension**: `.yml`
- **Lines**: 22
- **Characters**: 405

## Original Source

```yml
name: Spellcheck
on:
  push:
    branches: [main]
  pull_request:
    types:
      - opened
      - reopened
      - synchronize
      - ready_for_review
    paths:
      - "**/*"
jobs:
  spellcheck:
    # skip draft PRs
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Spellcheck
        run: ./scripts/spellcheck.sh

```

## Overview

YAML configuration file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

