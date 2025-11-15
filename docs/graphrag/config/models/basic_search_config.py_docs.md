# Documentation: graphrag/config/models/basic_search_config.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1162 bytes

## Metadata

- **Path**: `graphrag/config/models/basic_search_config.py`
- **Extension**: `.py`
- **Lines**: 33
- **Characters**: 1162

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Parameterization settings for the default configuration."""

from pydantic import BaseModel, Field

from graphrag.config.defaults import graphrag_config_defaults


class BasicSearchConfig(BaseModel):
    """The default configuration section for Cache."""

    prompt: str | None = Field(
        description="The basic search prompt to use.",
        default=graphrag_config_defaults.basic_search.prompt,
    )
    chat_model_id: str = Field(
        description="The model ID to use for basic search.",
        default=graphrag_config_defaults.basic_search.chat_model_id,
    )
    embedding_model_id: str = Field(
        description="The model ID to use for text embeddings.",
        default=graphrag_config_defaults.basic_search.embedding_model_id,
    )
    k: int = Field(
        description="The number of text units to include in search context.",
        default=graphrag_config_defaults.basic_search.k,
    )
    max_context_tokens: int = Field(
        description="The maximum tokens.",
        default=graphrag_config_defaults.basic_search.max_context_tokens,
    )

```

## Overview

**Module Description**: Parameterization settings for the default configuration.

**Classes**: BasicSearchConfig

**Key Imports**: graphrag.config.defaults, graphrag_config_defaults, pydantic, BaseModel

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

