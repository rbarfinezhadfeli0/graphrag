# Documentation: graphrag/prompt_tune/generator/entity_summarization_prompt.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1176 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/generator/entity_summarization_prompt.py`
- **Extension**: `.py`
- **Lines**: 39
- **Characters**: 1176

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Entity summarization prompt generation module."""

from pathlib import Path

from graphrag.prompt_tune.template.entity_summarization import (
    ENTITY_SUMMARIZATION_PROMPT,
)

ENTITY_SUMMARIZATION_FILENAME = "summarize_descriptions.txt"


def create_entity_summarization_prompt(
    persona: str,
    language: str,
    output_path: Path | None = None,
) -> str:
    """
    Create a prompt for entity summarization.

    Parameters
    ----------
    - persona (str): The persona to use for the entity summarization prompt
    - language (str): The language to use for the entity summarization prompt
    - output_path (Path | None): The path to write the prompt to. Default is None.
    """
    prompt = ENTITY_SUMMARIZATION_PROMPT.format(persona=persona, language=language)

    if output_path:
        output_path.mkdir(parents=True, exist_ok=True)

        output_path = output_path / ENTITY_SUMMARIZATION_FILENAME
        # Write file to output path
        with output_path.open("wb") as file:
            file.write(prompt.encode(encoding="utf-8", errors="strict"))

    return prompt

```

## Overview

**Module Description**: Entity summarization prompt generation module.

**Public Functions**: create_entity_summarization_prompt

**Key Imports**: pathlib, Path, graphrag.prompt_tune.template.entity_summarization

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

