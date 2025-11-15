# Documentation: graphrag/index/operations/summarize_communities/explode_communities.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 665 bytes

## Metadata

- **Path**: `graphrag/index/operations/summarize_communities/explode_communities.py`
- **Extension**: `.py`
- **Lines**: 23
- **Characters**: 665

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Explode a list of communities into nodes for filtering."""

import pandas as pd

from graphrag.data_model.schemas import (
    COMMUNITY_ID,
)


def explode_communities(
    communities: pd.DataFrame, entities: pd.DataFrame
) -> pd.DataFrame:
    """Explode a list of communities into nodes for filtering."""
    community_join = communities.explode("entity_ids").loc[
        :, ["community", "level", "entity_ids"]
    ]
    nodes = entities.merge(
        community_join, left_on="id", right_on="entity_ids", how="left"
    )
    return nodes.loc[nodes.loc[:, COMMUNITY_ID] != -1]

```

## Overview

**Module Description**: Explode a list of communities into nodes for filtering.

**Public Functions**: explode_communities

**Key Imports**: graphrag.data_model.schemas, pandas

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

