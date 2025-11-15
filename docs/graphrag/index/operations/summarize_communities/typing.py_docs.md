# Documentation: graphrag/index/operations/summarize_communities/typing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1401 bytes

## Metadata

- **Path**: `graphrag/index/operations/summarize_communities/typing.py`
- **Extension**: `.py`
- **Lines**: 63
- **Characters**: 1401

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing 'Finding' and 'CommunityReport' models."""

from collections.abc import Awaitable, Callable
from enum import Enum
from typing import Any

from typing_extensions import TypedDict

from graphrag.cache.pipeline_cache import PipelineCache
from graphrag.callbacks.workflow_callbacks import WorkflowCallbacks

ExtractedEntity = dict[str, Any]
StrategyConfig = dict[str, Any]
RowContext = dict[str, Any]
EntityTypes = list[str]
Claim = dict[str, Any]


class Finding(TypedDict):
    """Finding class definition."""

    summary: str
    explanation: str


class CommunityReport(TypedDict):
    """Community report class definition."""

    community: str | int
    title: str
    summary: str
    full_content: str
    full_content_json: str
    rank: float
    level: int
    rating_explanation: str
    findings: list[Finding]


CommunityReportsStrategy = Callable[
    [
        str | int,
        str,
        int,
        WorkflowCallbacks,
        PipelineCache,
        StrategyConfig,
    ],
    Awaitable[CommunityReport | None],
]


class CreateCommunityReportsStrategyType(str, Enum):
    """CreateCommunityReportsStrategyType class definition."""

    graph_intelligence = "graph_intelligence"

    def __repr__(self):
        """Get a string representation."""
        return f'"{self.value}"'

```

## Overview

**Module Description**: A module containing 'Finding' and 'CommunityReport' models.

**Classes**: Finding, CommunityReport, CreateCommunityReportsStrategyType

**Key Imports**: graphrag.cache.pipeline_cache, typing, PipelineCache, enum, Enum, collections.abc, WorkflowCallbacks, TypedDict, graphrag.callbacks.workflow_callbacks, Awaitable

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

