# Documentation: graphrag/callbacks/query_callbacks.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1094 bytes

## Metadata

- **Path**: `graphrag/callbacks/query_callbacks.py`
- **Extension**: `.py`
- **Lines**: 33
- **Characters**: 1094

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Query Callbacks."""

from typing import Any

from graphrag.callbacks.llm_callbacks import BaseLLMCallback
from graphrag.query.structured_search.base import SearchResult


class QueryCallbacks(BaseLLMCallback):
    """Callbacks used during query execution."""

    def on_context(self, context: Any) -> None:
        """Handle when context data is constructed."""

    def on_map_response_start(self, map_response_contexts: list[str]) -> None:
        """Handle the start of map operation."""

    def on_map_response_end(self, map_response_outputs: list[SearchResult]) -> None:
        """Handle the end of map operation."""

    def on_reduce_response_start(
        self, reduce_response_context: str | dict[str, Any]
    ) -> None:
        """Handle the start of reduce operation."""

    def on_reduce_response_end(self, reduce_response_output: str) -> None:
        """Handle the end of reduce operation."""

    def on_llm_new_token(self, token) -> None:
        """Handle when a new token is generated."""

```

## Overview

**Module Description**: Query Callbacks.

**Classes**: QueryCallbacks

**Public Functions**: on_context, on_map_response_start, on_reduce_response_start, on_llm_new_token, on_reduce_response_end, on_map_response_end

**Key Imports**: graphrag.callbacks.llm_callbacks, typing, graphrag.query.structured_search.base, BaseLLMCallback, SearchResult, Any

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

