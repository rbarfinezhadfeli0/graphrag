# Documentation: graphrag/callbacks/llm_callbacks.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 312 bytes

## Metadata

- **Path**: `graphrag/callbacks/llm_callbacks.py`
- **Extension**: `.py`
- **Lines**: 14
- **Characters**: 312

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""LLM Callbacks."""

from typing import Protocol


class BaseLLMCallback(Protocol):
    """Base class for LLM callbacks."""

    def on_llm_new_token(self, token: str):
        """Handle when a new token is generated."""
        ...

```

## Overview

**Module Description**: LLM Callbacks.

**Classes**: BaseLLMCallback

**Public Functions**: on_llm_new_token

**Key Imports**: Protocol, typing

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

