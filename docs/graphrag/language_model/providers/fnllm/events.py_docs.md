# Documentation: graphrag/language_model/providers/fnllm/events.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 680 bytes

## Metadata

- **Path**: `graphrag/language_model/providers/fnllm/events.py`
- **Extension**: `.py`
- **Lines**: 26
- **Characters**: 680

## Original Source

```py
# Copyright (c) 2025 Microsoft Corporation.
# Licensed under the MIT License

"""FNLLM llm events provider."""

from typing import Any

from fnllm.events import LLMEvents

from graphrag.index.typing.error_handler import ErrorHandlerFn


class FNLLMEvents(LLMEvents):
    """FNLLM events handler that calls the error handler."""

    def __init__(self, on_error: ErrorHandlerFn):
        self._on_error = on_error

    async def on_error(
        self,
        error: BaseException | None,
        traceback: str | None = None,
        arguments: dict[str, Any] | None = None,
    ) -> None:
        """Handle an fnllm error."""
        self._on_error(error, traceback, arguments)

```

## Overview

**Module Description**: FNLLM llm events provider.

**Classes**: FNLLMEvents

**Public Functions**: on_error

**Key Imports**: graphrag.index.typing.error_handler, LLMEvents, ErrorHandlerFn, typing, fnllm.events, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

