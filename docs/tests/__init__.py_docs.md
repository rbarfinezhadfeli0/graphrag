# Documentation: tests/__init__.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 506 bytes

## Metadata

- **Path**: `tests/__init__.py`
- **Extension**: `.py`
- **Lines**: 15
- **Characters**: 506

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License


"""Tests for the GraphRAG LLM module."""

# Register MOCK providers
from graphrag.config.enums import ModelType
from graphrag.language_model.factory import ModelFactory
from tests.mock_provider import MockChatLLM, MockEmbeddingLLM

ModelFactory.register_chat(ModelType.MockChat, lambda **kwargs: MockChatLLM(**kwargs))
ModelFactory.register_embedding(
    ModelType.MockEmbedding, lambda **kwargs: MockEmbeddingLLM(**kwargs)
)

```

## Overview

**Module Description**: Tests for the GraphRAG LLM module.

**Key Imports**: tests.mock_provider, ModelType, MockChatLLM, ModelFactory, graphrag.language_model.factory, graphrag.config.enums

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

