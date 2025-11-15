# Documentation: graphrag/index/typing/error_handler.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 232 bytes

## Metadata

- **Path**: `graphrag/index/typing/error_handler.py`
- **Extension**: `.py`
- **Lines**: 8
- **Characters**: 232

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Shared error handler types."""

from collections.abc import Callable

ErrorHandlerFn = Callable[[BaseException | None, str | None, dict | None], None]

```

## Overview

**Module Description**: Shared error handler types.

**Key Imports**: collections.abc, Callable

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

