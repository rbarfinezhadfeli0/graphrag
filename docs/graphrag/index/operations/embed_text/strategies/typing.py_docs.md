# Documentation: graphrag/index/operations/embed_text/strategies/typing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 650 bytes

## Metadata

- **Path**: `graphrag/index/operations/embed_text/strategies/typing.py`
- **Extension**: `.py`
- **Lines**: 28
- **Characters**: 650

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing 'TextEmbeddingResult' model."""

from collections.abc import Awaitable, Callable
from dataclasses import dataclass

from graphrag.cache.pipeline_cache import PipelineCache
from graphrag.callbacks.workflow_callbacks import WorkflowCallbacks


@dataclass
class TextEmbeddingResult:
    """Text embedding result class definition."""

    embeddings: list[list[float] | None] | None


TextEmbeddingStrategy = Callable[
    [
        list[str],
        WorkflowCallbacks,
        PipelineCache,
        dict,
    ],
    Awaitable[TextEmbeddingResult],
]

```

## Overview

**Module Description**: A module containing 'TextEmbeddingResult' model.

**Classes**: TextEmbeddingResult

**Key Imports**: graphrag.cache.pipeline_cache, dataclass, dataclasses, PipelineCache, collections.abc, WorkflowCallbacks, graphrag.callbacks.workflow_callbacks, Awaitable

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

