# Documentation: graphrag/index/workflows/update_clean_state.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 935 bytes

## Metadata

- **Path**: `graphrag/index/workflows/update_clean_state.py`
- **Extension**: `.py`
- **Lines**: 31
- **Characters**: 935

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing run_workflow method definition."""

import logging

from graphrag.config.models.graph_rag_config import GraphRagConfig
from graphrag.index.typing.context import PipelineRunContext
from graphrag.index.typing.workflow import WorkflowFunctionOutput

logger = logging.getLogger(__name__)


async def run_workflow(  # noqa: RUF029
    _config: GraphRagConfig,
    context: PipelineRunContext,
) -> WorkflowFunctionOutput:
    """Clean the state after the update."""
    logger.info("Workflow started: update_clean_state")
    keys_to_delete = [
        key_name
        for key_name in context.state
        if key_name.startswith("incremental_update_")
    ]

    for key_name in keys_to_delete:
        del context.state[key_name]

    logger.info("Workflow completed: update_clean_state")
    return WorkflowFunctionOutput(result=None)

```

## Overview

**Module Description**: A module containing run_workflow method definition.

**Public Functions**: run_workflow

**Key Imports**: WorkflowFunctionOutput, PipelineRunContext, graphrag.index.typing.context, graphrag.config.models.graph_rag_config, graphrag.index.typing.workflow, GraphRagConfig, logging

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

