# Documentation: graphrag/data_model/types.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 214 bytes

## Metadata

- **Path**: `graphrag/data_model/types.py`
- **Extension**: `.py`
- **Lines**: 8
- **Characters**: 214

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Common types for the GraphRAG knowledge model."""

from collections.abc import Callable

TextEmbedder = Callable[[str], list[float]]

```

## Overview

**Module Description**: Common types for the GraphRAG knowledge model.

**Key Imports**: collections.abc, Callable

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

