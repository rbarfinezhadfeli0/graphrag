# Documentation: graphrag/index/workflows/update_final_documents.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1188 bytes

## Metadata

- **Path**: `graphrag/index/workflows/update_final_documents.py`
- **Extension**: `.py`
- **Lines**: 34
- **Characters**: 1188

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing run_workflow method definition."""

import logging

from graphrag.config.models.graph_rag_config import GraphRagConfig
from graphrag.index.run.utils import get_update_storages
from graphrag.index.typing.context import PipelineRunContext
from graphrag.index.typing.workflow import WorkflowFunctionOutput
from graphrag.index.update.incremental_index import concat_dataframes

logger = logging.getLogger(__name__)


async def run_workflow(
    config: GraphRagConfig,
    context: PipelineRunContext,
) -> WorkflowFunctionOutput:
    """Update the documents from a incremental index run."""
    logger.info("Workflow started: update_final_documents")
    output_storage, previous_storage, delta_storage = get_update_storages(
        config, context.state["update_timestamp"]
    )

    final_documents = await concat_dataframes(
        "documents", previous_storage, delta_storage, output_storage
    )

    context.state["incremental_update_final_documents"] = final_documents

    logger.info("Workflow completed: update_final_documents")
    return WorkflowFunctionOutput(result=None)

```

## Overview

**Module Description**: A module containing run_workflow method definition.

**Public Functions**: run_workflow

**Key Imports**: WorkflowFunctionOutput, graphrag.index.run.utils, get_update_storages, graphrag.index.typing.context, graphrag.config.models.graph_rag_config, PipelineRunContext, concat_dataframes, graphrag.index.update.incremental_index, graphrag.index.typing.workflow, a

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

