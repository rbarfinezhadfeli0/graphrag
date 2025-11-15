# Documentation: graphrag/index/operations/compute_degree.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 440 bytes

## Metadata

- **Path**: `graphrag/index/operations/compute_degree.py`
- **Extension**: `.py`
- **Lines**: 15
- **Characters**: 440

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing create_graph definition."""

import networkx as nx
import pandas as pd


def compute_degree(graph: nx.Graph) -> pd.DataFrame:
    """Create a new DataFrame with the degree of each node in the graph."""
    return pd.DataFrame([
        {"title": node, "degree": int(degree)}
        for node, degree in graph.degree  # type: ignore
    ])

```

## Overview

**Module Description**: A module containing create_graph definition.

**Public Functions**: compute_degree

**Key Imports**: networkx, pandas

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

