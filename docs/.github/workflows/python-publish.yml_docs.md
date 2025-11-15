# Documentation: .github/workflows/python-publish.yml
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1193 bytes

## Metadata

- **Path**: `.github/workflows/python-publish.yml`
- **Extension**: `.yml`
- **Lines**: 52
- **Characters**: 1193

## Original Source

```yml
name: Python Publish (pypi)
on:
  release:
    types: [created]
  push:
    branches: [main]

env:
  PYTHON_VERSION: "3.10"

jobs:
  publish:
    name: Upload release to PyPI
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: pypi
      url: https://pypi.org/p/graphrag
    permissions:
      id-token: write # IMPORTANT: this permission is mandatory for trusted publishing

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          fetch-tags: true

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}

      - name: Install uv
        uses: astral-sh/setup-uv@v6

      - name: Install dependencies
        shell: bash
        run: uv sync

      - name: Export Publication Version
        run: echo "version=$(uv version --short)" >> $GITHUB_OUTPUT

      - name: Build Distributable
        shell: bash
        run: uv build

      - name: Publish package distributions to PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
        with:
          packages-dir: dist
          skip-existing: true
          verbose: true

```

## Overview

YAML configuration file.

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

