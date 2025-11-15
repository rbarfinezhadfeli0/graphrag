# Documentation: graphrag/tokenizer/get_tokenizer.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1677 bytes

## Metadata

- **Path**: `graphrag/tokenizer/get_tokenizer.py`
- **Extension**: `.py`
- **Lines**: 41
- **Characters**: 1677

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Get Tokenizer."""

from graphrag.config.defaults import ENCODING_MODEL
from graphrag.config.models.language_model_config import LanguageModelConfig
from graphrag.tokenizer.litellm_tokenizer import LitellmTokenizer
from graphrag.tokenizer.tiktoken_tokenizer import TiktokenTokenizer
from graphrag.tokenizer.tokenizer import Tokenizer


def get_tokenizer(
    model_config: LanguageModelConfig | None = None,
    encoding_model: str = ENCODING_MODEL,
) -> Tokenizer:
    """
    Get the tokenizer for the given model configuration or fallback to a tiktoken based tokenizer.

    Args
    ----
        model_config: LanguageModelConfig, optional
            The model configuration. If not provided or model_config.encoding_model is manually set,
            use a tiktoken based tokenizer. Otherwise, use a LitellmTokenizer based on the model name.
            LiteLLM supports token encoding/decoding for the range of models it supports.
        encoding_model: str, optional
            A tiktoken encoding model to use if no model configuration is provided. Only used if a
            model configuration is not provided.

    Returns
    -------
        An instance of a Tokenizer.
    """
    if model_config is not None:
        if model_config.encoding_model.strip() != "":
            # User has manually specified a tiktoken encoding model to use for the provided model configuration.
            return TiktokenTokenizer(encoding_name=model_config.encoding_model)

        return LitellmTokenizer(model_name=model_config.model)

    return TiktokenTokenizer(encoding_name=encoding_model)

```

## Overview

**Module Description**: Get Tokenizer.

**Public Functions**: get_tokenizer

**Key Imports**: graphrag.config.models.language_model_config, graphrag.tokenizer.litellm_tokenizer, ENCODING_MODEL, TiktokenTokenizer, LitellmTokenizer, LanguageModelConfig, Tokenizer, graphrag.tokenizer.tiktoken_tokenizer, graphrag.tokenizer.tokenizer, graphrag.config.defaults

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

