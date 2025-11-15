# Documentation: graphrag/index/operations/embed_text/strategies/mock.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1254 bytes

## Metadata

- **Path**: `graphrag/index/operations/embed_text/strategies/mock.py`
- **Extension**: `.py`
- **Lines**: 35
- **Characters**: 1254

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing run and _embed_text methods definitions."""

import random
from collections.abc import Iterable
from typing import Any

from graphrag.cache.pipeline_cache import PipelineCache
from graphrag.callbacks.workflow_callbacks import WorkflowCallbacks
from graphrag.index.operations.embed_text.strategies.typing import TextEmbeddingResult
from graphrag.logger.progress import ProgressTicker, progress_ticker


async def run(  # noqa RUF029 async is required for interface
    input: list[str],
    callbacks: WorkflowCallbacks,
    cache: PipelineCache,
    _args: dict[str, Any],
) -> TextEmbeddingResult:
    """Run the Claim extraction chain."""
    input = input if isinstance(input, Iterable) else [input]
    ticker = progress_ticker(
        callbacks.progress, len(input), description="generate embeddings progress: "
    )
    return TextEmbeddingResult(
        embeddings=[_embed_text(cache, text, ticker) for text in input]
    )


def _embed_text(_cache: PipelineCache, _text: str, tick: ProgressTicker) -> list[float]:
    """Embed a single piece of text."""
    tick(1)
    return [random.random(), random.random(), random.random()]  # noqa S311

```

## Overview

**Module Description**: A module containing run and _embed_text methods definitions.

**Public Functions**: run

**Key Imports**: random, graphrag.cache.pipeline_cache, Iterable, graphrag.index.operations.embed_text.strategies.typing, typing, PipelineCache, collections.abc, TextEmbeddingResult, WorkflowCallbacks, graphrag.logger.progress

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

