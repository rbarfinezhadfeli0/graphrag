# Documentation: unified-search-app/app/rag/typing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 553 bytes

## Metadata

- **Path**: `unified-search-app/app/rag/typing.py`
- **Extension**: `.py`
- **Lines**: 28
- **Characters**: 553

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Typing module."""

from dataclasses import dataclass
from enum import Enum

import pandas as pd


class SearchType(Enum):
    """SearchType class definition."""

    Basic = "basic"
    Local = "local"
    Global = "global"
    Drift = "drift"


@dataclass
class SearchResult:
    """SearchResult class definition."""

    # create a dataclass to store the search result of each algorithm
    search_type: SearchType
    response: str
    context: dict[str, pd.DataFrame]

```

## Overview

**Module Description**: Typing module.

**Classes**: SearchResult, SearchType

**Key Imports**: dataclass, dataclasses, enum, Enum, pandas

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

