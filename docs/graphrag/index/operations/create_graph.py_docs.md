# Documentation: graphrag/index/operations/create_graph.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 640 bytes

## Metadata

- **Path**: `graphrag/index/operations/create_graph.py`
- **Extension**: `.py`
- **Lines**: 23
- **Characters**: 640

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing create_graph definition."""

import networkx as nx
import pandas as pd


def create_graph(
    edges: pd.DataFrame,
    edge_attr: list[str | int] | None = None,
    nodes: pd.DataFrame | None = None,
    node_id: str = "title",
) -> nx.Graph:
    """Create a networkx graph from nodes and edges dataframes."""
    graph = nx.from_pandas_edgelist(edges, edge_attr=edge_attr)

    if nodes is not None:
        nodes.set_index(node_id, inplace=True)
        graph.add_nodes_from((n, dict(d)) for n, d in nodes.iterrows())

    return graph

```

## Overview

**Module Description**: A module containing create_graph definition.

**Public Functions**: create_graph

**Key Imports**: networkx, pandas, nodes

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

