# Documentation: graphrag/prompt_tune/generator/persona.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 942 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/generator/persona.py`
- **Extension**: `.py`
- **Lines**: 27
- **Characters**: 942

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Persona generating module for fine-tuning GraphRAG prompts."""

from graphrag.language_model.protocol.base import ChatModel
from graphrag.prompt_tune.defaults import DEFAULT_TASK
from graphrag.prompt_tune.prompt.persona import GENERATE_PERSONA_PROMPT


async def generate_persona(
    model: ChatModel, domain: str, task: str = DEFAULT_TASK
) -> str:
    """Generate an LLM persona to use for GraphRAG prompts.

    Parameters
    ----------
    - llm (CompletionLLM): The LLM to use for generation
    - domain (str): The domain to generate a persona for
    - task (str): The task to generate a persona for. Default is DEFAULT_TASK
    """
    formatted_task = task.format(domain=domain)
    persona_prompt = GENERATE_PERSONA_PROMPT.format(sample_task=formatted_task)

    response = await model.achat(persona_prompt)

    return str(response.output.content)

```

## Overview

**Module Description**: Persona generating module for fine-tuning GraphRAG prompts.

**Public Functions**: generate_persona

**Key Imports**: graphrag.prompt_tune.prompt.persona, graphrag.prompt_tune.defaults, graphrag.language_model.protocol.base, GENERATE_PERSONA_PROMPT, ChatModel, DEFAULT_TASK

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

