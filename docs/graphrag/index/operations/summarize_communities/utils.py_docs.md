# Documentation: graphrag/index/operations/summarize_communities/utils.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 499 bytes

## Metadata

- **Path**: `graphrag/index/operations/summarize_communities/utils.py`
- **Extension**: `.py`
- **Lines**: 17
- **Characters**: 499

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing community report generation utilities."""

import pandas as pd

import graphrag.data_model.schemas as schemas


def get_levels(
    df: pd.DataFrame, level_column: str = schemas.COMMUNITY_LEVEL
) -> list[int]:
    """Get the levels of the communities."""
    levels = df[level_column].dropna().unique()
    levels = [int(lvl) for lvl in levels if lvl != -1]
    return sorted(levels, reverse=True)

```

## Overview

**Module Description**: A module containing community report generation utilities.

**Public Functions**: get_levels

**Key Imports**: graphrag.data_model.schemas, pandas

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

