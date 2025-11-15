# Documentation: graphrag/prompt_tune/generator/language.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 842 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/generator/language.py`
- **Extension**: `.py`
- **Lines**: 27
- **Characters**: 842

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Language detection for GraphRAG prompts."""

from graphrag.language_model.protocol.base import ChatModel
from graphrag.prompt_tune.prompt.language import DETECT_LANGUAGE_PROMPT


async def detect_language(model: ChatModel, docs: str | list[str]) -> str:
    """Detect input language to use for GraphRAG prompts.

    Parameters
    ----------
    - llm (CompletionLLM): The LLM to use for generation
    - docs (str | list[str]): The docs to detect language from

    Returns
    -------
    - str: The detected language.
    """
    docs_str = " ".join(docs) if isinstance(docs, list) else docs
    language_prompt = DETECT_LANGUAGE_PROMPT.format(input_text=docs_str)

    response = await model.achat(language_prompt)

    return str(response.output.content)

```

## Overview

**Module Description**: Language detection for GraphRAG prompts.

**Public Functions**: detect_language

**Key Imports**: DETECT_LANGUAGE_PROMPT, graphrag.language_model.protocol.base, ChatModel, Returns, graphrag.prompt_tune.prompt.language

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

