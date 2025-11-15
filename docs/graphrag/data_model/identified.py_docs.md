# Documentation: graphrag/data_model/identified.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 449 bytes

## Metadata

- **Path**: `graphrag/data_model/identified.py`
- **Extension**: `.py`
- **Lines**: 17
- **Characters**: 449

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A package containing the 'Identified' protocol."""

from dataclasses import dataclass


@dataclass
class Identified:
    """A protocol for an item with an ID."""

    id: str
    """The ID of the item."""

    short_id: str | None
    """Human readable ID used to refer to this community in prompts or texts displayed to users, such as in a report text (optional)."""

```

## Overview

**Module Description**: A package containing the 'Identified' protocol.

**Classes**: Identified

**Key Imports**: dataclass, dataclasses

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

