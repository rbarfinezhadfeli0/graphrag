# Documentation: graphrag/prompt_tune/types.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 407 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/types.py`
- **Extension**: `.py`
- **Lines**: 19
- **Characters**: 407

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Types for prompt tuning."""

from enum import Enum


class DocSelectionType(str, Enum):
    """The type of document selection to use."""

    ALL = "all"
    RANDOM = "random"
    TOP = "top"
    AUTO = "auto"

    def __str__(self):
        """Return the string representation of the enum value."""
        return self.value

```

## Overview

**Module Description**: Types for prompt tuning.

**Classes**: DocSelectionType

**Key Imports**: enum, Enum

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

