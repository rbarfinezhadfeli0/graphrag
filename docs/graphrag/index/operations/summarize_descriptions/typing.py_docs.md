# Documentation: graphrag/index/operations/summarize_descriptions/typing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1072 bytes

## Metadata

- **Path**: `graphrag/index/operations/summarize_descriptions/typing.py`
- **Extension**: `.py`
- **Lines**: 48
- **Characters**: 1072

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing 'SummarizedDescriptionResult' model."""

from collections.abc import Awaitable, Callable
from dataclasses import dataclass
from enum import Enum
from typing import Any, NamedTuple

from graphrag.cache.pipeline_cache import PipelineCache

StrategyConfig = dict[str, Any]


@dataclass
class SummarizedDescriptionResult:
    """Entity summarization result class definition."""

    id: str | tuple[str, str]
    description: str


SummarizationStrategy = Callable[
    [
        str | tuple[str, str],
        list[str],
        PipelineCache,
        StrategyConfig,
    ],
    Awaitable[SummarizedDescriptionResult],
]


class DescriptionSummarizeRow(NamedTuple):
    """DescriptionSummarizeRow class definition."""

    graph: Any


class SummarizeStrategyType(str, Enum):
    """SummarizeStrategyType class definition."""

    graph_intelligence = "graph_intelligence"

    def __repr__(self):
        """Get a string representation."""
        return f'"{self.value}"'

```

## Overview

**Module Description**: A module containing 'SummarizedDescriptionResult' model.

**Classes**: SummarizeStrategyType, SummarizedDescriptionResult, DescriptionSummarizeRow

**Key Imports**: graphrag.cache.pipeline_cache, typing, dataclass, dataclasses, enum, PipelineCache, Enum, collections.abc, Awaitable, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

