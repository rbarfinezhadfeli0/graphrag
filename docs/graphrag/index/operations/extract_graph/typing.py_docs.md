# Documentation: graphrag/index/operations/extract_graph/typing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1237 bytes

## Metadata

- **Path**: `graphrag/index/operations/extract_graph/typing.py`
- **Extension**: `.py`
- **Lines**: 57
- **Characters**: 1237

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing 'Document' and 'EntityExtractionResult' models."""

from collections.abc import Awaitable, Callable
from dataclasses import dataclass
from enum import Enum
from typing import Any

import networkx as nx

from graphrag.cache.pipeline_cache import PipelineCache

ExtractedEntity = dict[str, Any]
ExtractedRelationship = dict[str, Any]
StrategyConfig = dict[str, Any]
EntityTypes = list[str]


@dataclass
class Document:
    """Document class definition."""

    text: str
    id: str


@dataclass
class EntityExtractionResult:
    """Entity extraction result class definition."""

    entities: list[ExtractedEntity]
    relationships: list[ExtractedRelationship]
    graph: nx.Graph | None


EntityExtractStrategy = Callable[
    [
        list[Document],
        EntityTypes,
        PipelineCache,
        StrategyConfig,
    ],
    Awaitable[EntityExtractionResult],
]


class ExtractEntityStrategyType(str, Enum):
    """ExtractEntityStrategyType class definition."""

    graph_intelligence = "graph_intelligence"
    nltk = "nltk"

    def __repr__(self):
        """Get a string representation."""
        return f'"{self.value}"'

```

## Overview

**Module Description**: A module containing 'Document' and 'EntityExtractionResult' models.

**Classes**: Document, ExtractEntityStrategyType, EntityExtractionResult

**Key Imports**: graphrag.cache.pipeline_cache, typing, dataclass, dataclasses, enum, networkx, PipelineCache, Enum, collections.abc, Awaitable

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

