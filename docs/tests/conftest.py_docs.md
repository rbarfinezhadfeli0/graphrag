# Documentation: tests/conftest.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 217 bytes

## Metadata

- **Path**: `tests/conftest.py`
- **Extension**: `.py`
- **Lines**: 8
- **Characters**: 217

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License


def pytest_addoption(parser):
    parser.addoption(
        "--run_slow", action="store_true", default=False, help="run slow tests"
    )

```

## Overview

**Public Functions**: pytest_addoption

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

