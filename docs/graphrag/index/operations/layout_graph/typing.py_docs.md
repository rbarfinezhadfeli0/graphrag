# Documentation: graphrag/index/operations/layout_graph/typing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 590 bytes

## Metadata

- **Path**: `graphrag/index/operations/layout_graph/typing.py`
- **Extension**: `.py`
- **Lines**: 27
- **Characters**: 590

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

# Use this for now instead of a wrapper
"""A module containing 'NodePosition' model."""

from dataclasses import dataclass


@dataclass
class NodePosition:
    """Node position class definition."""

    label: str
    cluster: str
    size: float

    x: float
    y: float
    z: float | None = None

    def to_pandas(self) -> tuple[str, float, float, str, float]:
        """To pandas method definition."""
        return self.label, self.x, self.y, self.cluster, self.size


GraphLayout = list[NodePosition]

```

## Overview

**Module Description**: A module containing 'NodePosition' model.

**Classes**: NodePosition

**Public Functions**: to_pandas

**Key Imports**: dataclass, dataclasses

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

