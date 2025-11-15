# Documentation: graphrag/index/typing/workflow.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 990 bytes

## Metadata

- **Path**: `graphrag/index/typing/workflow.py`
- **Extension**: `.py`
- **Lines**: 28
- **Characters**: 990

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Pipeline workflow types."""

from collections.abc import Awaitable, Callable
from dataclasses import dataclass
from typing import Any

from graphrag.config.models.graph_rag_config import GraphRagConfig
from graphrag.index.typing.context import PipelineRunContext


@dataclass
class WorkflowFunctionOutput:
    """Data container for Workflow function results."""

    result: Any | None
    """The result of the workflow function. This can be anything - we use it only for logging downstream, and expect each workflow function to write official outputs to the provided storage."""
    stop: bool = False
    """Flag to indicate if the workflow should stop after this function. This should only be used when continuation could cause an unstable failure."""


WorkflowFunction = Callable[
    [GraphRagConfig, PipelineRunContext],
    Awaitable[WorkflowFunctionOutput],
]
Workflow = tuple[str, WorkflowFunction]

```

## Overview

**Module Description**: Pipeline workflow types.

**Classes**: WorkflowFunctionOutput

**Key Imports**: typing, dataclass, dataclasses, graphrag.config.models.graph_rag_config, graphrag.index.typing.context, PipelineRunContext, collections.abc, GraphRagConfig, Awaitable, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

