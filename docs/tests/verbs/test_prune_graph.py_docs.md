# Documentation: tests/verbs/test_prune_graph.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 902 bytes

## Metadata

- **Path**: `tests/verbs/test_prune_graph.py`
- **Extension**: `.py`
- **Lines**: 31
- **Characters**: 902

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

from graphrag.config.create_graphrag_config import create_graphrag_config
from graphrag.config.models.prune_graph_config import PruneGraphConfig
from graphrag.index.workflows.prune_graph import (
    run_workflow,
)
from graphrag.utils.storage import load_table_from_storage

from .util import (
    DEFAULT_MODEL_CONFIG,
    create_test_context,
)


async def test_prune_graph():
    context = await create_test_context(
        storage=["entities", "relationships"],
    )

    config = create_graphrag_config({"models": DEFAULT_MODEL_CONFIG})
    config.prune_graph = PruneGraphConfig(
        min_node_freq=4, min_node_degree=0, min_edge_weight_pct=0
    )

    await run_workflow(config, context)

    nodes_actual = await load_table_from_storage("entities", context.output_storage)

    assert len(nodes_actual) == 20

```

## Overview

**Public Functions**: test_prune_graph

**Key Imports**: load_table_from_storage, graphrag.config.models.prune_graph_config, graphrag.utils.storage, create_graphrag_config, PruneGraphConfig, graphrag.index.workflows.prune_graph, graphrag.config.create_graphrag_config

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

