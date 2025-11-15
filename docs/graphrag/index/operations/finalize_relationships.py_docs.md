# Documentation: graphrag/index/operations/finalize_relationships.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1412 bytes

## Metadata

- **Path**: `graphrag/index/operations/finalize_relationships.py`
- **Extension**: `.py`
- **Lines**: 44
- **Characters**: 1412

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""All the steps to transform final relationships."""

from uuid import uuid4

import pandas as pd

from graphrag.data_model.schemas import RELATIONSHIPS_FINAL_COLUMNS
from graphrag.index.operations.compute_degree import compute_degree
from graphrag.index.operations.compute_edge_combined_degree import (
    compute_edge_combined_degree,
)
from graphrag.index.operations.create_graph import create_graph


def finalize_relationships(
    relationships: pd.DataFrame,
) -> pd.DataFrame:
    """All the steps to transform final relationships."""
    graph = create_graph(relationships, edge_attr=["weight"])
    degrees = compute_degree(graph)

    final_relationships = relationships.drop_duplicates(subset=["source", "target"])
    final_relationships["combined_degree"] = compute_edge_combined_degree(
        final_relationships,
        degrees,
        node_name_column="title",
        node_degree_column="degree",
        edge_source_column="source",
        edge_target_column="target",
    )

    final_relationships.reset_index(inplace=True)
    final_relationships["human_readable_id"] = final_relationships.index
    final_relationships["id"] = final_relationships["human_readable_id"].apply(
        lambda _x: str(uuid4())
    )

    return final_relationships.loc[
        :,
        RELATIONSHIPS_FINAL_COLUMNS,
    ]

```

## Overview

**Module Description**: All the steps to transform final relationships.

**Public Functions**: finalize_relationships

**Key Imports**: create_graph, RELATIONSHIPS_FINAL_COLUMNS, uuid4, graphrag.data_model.schemas, graphrag.index.operations.compute_degree, graphrag.index.operations.compute_edge_combined_degree, uuid, compute_degree, pandas, graphrag.index.operations.create_graph

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

