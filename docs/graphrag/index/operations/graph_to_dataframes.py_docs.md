# Documentation: graphrag/index/operations/graph_to_dataframes.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1313 bytes

## Metadata

- **Path**: `graphrag/index/operations/graph_to_dataframes.py`
- **Extension**: `.py`
- **Lines**: 38
- **Characters**: 1313

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing create_graph definition."""

import networkx as nx
import pandas as pd


def graph_to_dataframes(
    graph: nx.Graph,
    node_columns: list[str] | None = None,
    edge_columns: list[str] | None = None,
    node_id: str = "title",
) -> tuple[pd.DataFrame, pd.DataFrame]:
    """Deconstructs an nx.Graph into nodes and edges dataframes."""
    # nx graph nodes are a tuple, and creating a df from them results in the id being the index
    nodes = pd.DataFrame.from_dict(dict(graph.nodes(data=True)), orient="index")
    nodes[node_id] = nodes.index
    nodes.reset_index(inplace=True, drop=True)

    edges = nx.to_pandas_edgelist(graph)

    # we don't deal in directed graphs, but we do need to ensure consistent ordering for df joins
    # nx loses the initial ordering
    edges["min_source"] = edges[["source", "target"]].min(axis=1)
    edges["max_target"] = edges[["source", "target"]].max(axis=1)
    edges = edges.drop(columns=["source", "target"]).rename(
        columns={"min_source": "source", "max_target": "target"}  # type: ignore
    )

    if node_columns:
        nodes = nodes.loc[:, node_columns]

    if edge_columns:
        edges = edges.loc[:, edge_columns]

    return (nodes, edges)

```

## Overview

**Module Description**: A module containing create_graph definition.

**Public Functions**: graph_to_dataframes

**Key Imports**: networkx, pandas, them

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

