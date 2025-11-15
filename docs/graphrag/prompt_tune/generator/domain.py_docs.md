# Documentation: graphrag/prompt_tune/generator/domain.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 856 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/generator/domain.py`
- **Extension**: `.py`
- **Lines**: 27
- **Characters**: 856

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Domain generation for GraphRAG prompts."""

from graphrag.language_model.protocol.base import ChatModel
from graphrag.prompt_tune.prompt.domain import GENERATE_DOMAIN_PROMPT


async def generate_domain(model: ChatModel, docs: str | list[str]) -> str:
    """Generate an LLM persona to use for GraphRAG prompts.

    Parameters
    ----------
    - llm (CompletionLLM): The LLM to use for generation
    - docs (str | list[str]): The domain to generate a persona for

    Returns
    -------
    - str: The generated domain prompt response.
    """
    docs_str = " ".join(docs) if isinstance(docs, list) else docs
    domain_prompt = GENERATE_DOMAIN_PROMPT.format(input_text=docs_str)

    response = await model.achat(domain_prompt)

    return str(response.output.content)

```

## Overview

**Module Description**: Domain generation for GraphRAG prompts.

**Public Functions**: generate_domain

**Key Imports**: ChatModel, graphrag.prompt_tune.prompt.domain, graphrag.language_model.protocol.base, GENERATE_DOMAIN_PROMPT

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

