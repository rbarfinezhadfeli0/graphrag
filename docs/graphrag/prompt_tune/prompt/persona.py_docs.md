# Documentation: graphrag/prompt_tune/prompt/persona.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 618 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/prompt/persona.py`
- **Extension**: `.py`
- **Lines**: 13
- **Characters**: 618

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Fine-tuning prompts for persona generation."""

GENERATE_PERSONA_PROMPT = """
You are an intelligent assistant that helps a human to analyze the information in a text document.
Given a specific type of task and sample text, help the user by generating a 3 to 4 sentence description of an expert who could help solve the problem.
Use a format similar to the following:
You are an expert {{role}}. You are skilled at {{relevant skills}}. You are adept at helping people with {{specific task}}.

task: {sample_task}
persona description:"""

```

## Overview

**Module Description**: Fine-tuning prompts for persona generation.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

