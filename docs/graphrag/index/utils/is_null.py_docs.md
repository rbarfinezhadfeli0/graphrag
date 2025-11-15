# Documentation: graphrag/index/utils/is_null.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 408 bytes

## Metadata

- **Path**: `graphrag/index/utils/is_null.py`
- **Extension**: `.py`
- **Lines**: 19
- **Characters**: 408

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Defines the is_null utility."""

import math
from typing import Any


def is_null(value: Any) -> bool:
    """Check if value is null or is nan."""

    def is_none() -> bool:
        return value is None

    def is_nan() -> bool:
        return isinstance(value, float) and math.isnan(value)

    return is_none() or is_nan()

```

## Overview

**Module Description**: Defines the is_null utility.

**Public Functions**: is_none, is_nan, is_null

**Key Imports**: Any, math, typing

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

