# Documentation: tests/unit/indexing/verbs/helpers/mock_llm.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 484 bytes

## Metadata

- **Path**: `tests/unit/indexing/verbs/helpers/mock_llm.py`
- **Extension**: `.py`
- **Lines**: 13
- **Characters**: 484

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License
from pydantic import BaseModel

from graphrag.language_model.manager import ModelManager
from graphrag.language_model.protocol.base import ChatModel


def create_mock_llm(responses: list[str | BaseModel], name: str = "mock") -> ChatModel:
    """Creates a mock LLM that returns the given responses."""
    return ModelManager().get_or_create_chat_model(
        name, "mock_chat", responses=responses
    )

```

## Overview

**Public Functions**: create_mock_llm

**Key Imports**: graphrag.language_model.manager, pydantic, graphrag.language_model.protocol.base, BaseModel, ChatModel, ModelManager

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

