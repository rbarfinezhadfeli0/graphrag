# Documentation: graphrag/index/workflows/load_input_documents.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1371 bytes

## Metadata

- **Path**: `graphrag/index/workflows/load_input_documents.py`
- **Extension**: `.py`
- **Lines**: 43
- **Characters**: 1371

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing run_workflow method definition."""

import logging

import pandas as pd

from graphrag.config.models.graph_rag_config import GraphRagConfig
from graphrag.config.models.input_config import InputConfig
from graphrag.index.input.factory import create_input
from graphrag.index.typing.context import PipelineRunContext
from graphrag.index.typing.workflow import WorkflowFunctionOutput
from graphrag.storage.pipeline_storage import PipelineStorage
from graphrag.utils.storage import write_table_to_storage

logger = logging.getLogger(__name__)


async def run_workflow(
    config: GraphRagConfig,
    context: PipelineRunContext,
) -> WorkflowFunctionOutput:
    """Load and parse input documents into a standard format."""
    output = await load_input_documents(
        config.input,
        context.input_storage,
    )

    logger.info("Final # of rows loaded: %s", len(output))
    context.stats.num_documents = len(output)

    await write_table_to_storage(output, "documents", context.output_storage)

    return WorkflowFunctionOutput(result=output)


async def load_input_documents(
    config: InputConfig, storage: PipelineStorage
) -> pd.DataFrame:
    """Load and parse input documents into a standard format."""
    return await create_input(config, storage)

```

## Overview

**Module Description**: A module containing run_workflow method definition.

**Public Functions**: run_workflow, load_input_documents

**Key Imports**: WorkflowFunctionOutput, InputConfig, PipelineStorage, write_table_to_storage, graphrag.config.models.input_config, graphrag.index.typing.context, graphrag.config.models.graph_rag_config, PipelineRunContext, graphrag.utils.storage, graphrag.index.typing.workflow

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

