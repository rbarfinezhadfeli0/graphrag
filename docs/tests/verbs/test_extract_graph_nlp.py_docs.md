# Documentation: tests/verbs/test_extract_graph_nlp.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1082 bytes

## Metadata

- **Path**: `tests/verbs/test_extract_graph_nlp.py`
- **Extension**: `.py`
- **Lines**: 35
- **Characters**: 1082

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

from graphrag.config.create_graphrag_config import create_graphrag_config
from graphrag.index.workflows.extract_graph_nlp import (
    run_workflow,
)
from graphrag.utils.storage import load_table_from_storage

from .util import (
    DEFAULT_MODEL_CONFIG,
    create_test_context,
)


async def test_extract_graph_nlp():
    context = await create_test_context(
        storage=["text_units"],
    )

    config = create_graphrag_config({"models": DEFAULT_MODEL_CONFIG})

    await run_workflow(config, context)

    nodes_actual = await load_table_from_storage("entities", context.output_storage)
    edges_actual = await load_table_from_storage(
        "relationships", context.output_storage
    )

    # this will be the raw count of entities and edges with no pruning
    # with NLP it is deterministic, so we can assert exact row counts
    assert len(nodes_actual) == 1148
    assert len(nodes_actual.columns) == 5
    assert len(edges_actual) == 29445
    assert len(edges_actual.columns) == 5

```

## Overview

**Public Functions**: test_extract_graph_nlp

**Key Imports**: load_table_from_storage, graphrag.config.create_graphrag_config, graphrag.utils.storage, create_graphrag_config, graphrag.index.workflows.extract_graph_nlp

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

