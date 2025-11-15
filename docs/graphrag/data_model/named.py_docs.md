# Documentation: graphrag/data_model/named.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 361 bytes

## Metadata

- **Path**: `graphrag/data_model/named.py`
- **Extension**: `.py`
- **Lines**: 16
- **Characters**: 361

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A package containing the 'Named' protocol."""

from dataclasses import dataclass

from graphrag.data_model.identified import Identified


@dataclass
class Named(Identified):
    """A protocol for an item with a name/title."""

    title: str
    """The name/title of the item."""

```

## Overview

**Module Description**: A package containing the 'Named' protocol.

**Classes**: Named

**Key Imports**: dataclass, dataclasses, Identified, graphrag.data_model.identified

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

