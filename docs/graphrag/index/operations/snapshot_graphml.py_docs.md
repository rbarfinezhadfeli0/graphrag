# Documentation: graphrag/index/operations/snapshot_graphml.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 550 bytes

## Metadata

- **Path**: `graphrag/index/operations/snapshot_graphml.py`
- **Extension**: `.py`
- **Lines**: 18
- **Characters**: 550

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing snapshot_graphml method definition."""

import networkx as nx

from graphrag.storage.pipeline_storage import PipelineStorage


async def snapshot_graphml(
    input: str | nx.Graph,
    name: str,
    storage: PipelineStorage,
) -> None:
    """Take a entire snapshot of a graph to standard graphml format."""
    graphml = input if isinstance(input, str) else "\n".join(nx.generate_graphml(input))
    await storage.set(name + ".graphml", graphml)

```

## Overview

**Module Description**: A module containing snapshot_graphml method definition.

**Public Functions**: snapshot_graphml

**Key Imports**: networkx, graphrag.storage.pipeline_storage, PipelineStorage

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

