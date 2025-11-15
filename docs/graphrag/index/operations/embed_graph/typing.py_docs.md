# Documentation: graphrag/index/operations/embed_graph/typing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 315 bytes

## Metadata

- **Path**: `graphrag/index/operations/embed_graph/typing.py`
- **Extension**: `.py`
- **Lines**: 12
- **Characters**: 315

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing different lists and dictionaries."""

# Use this for now instead of a wrapper
from typing import Any

NodeList = list[str]
EmbeddingList = list[Any]
NodeEmbeddings = dict[str, list[float]]
"""Label -> Embedding"""

```

## Overview

**Module Description**: A module containing different lists and dictionaries.

**Key Imports**: Any, typing

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

