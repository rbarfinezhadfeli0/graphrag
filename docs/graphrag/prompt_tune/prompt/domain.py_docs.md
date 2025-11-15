# Documentation: graphrag/prompt_tune/prompt/domain.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 492 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/prompt/domain.py`
- **Extension**: `.py`
- **Lines**: 12
- **Characters**: 492

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Fine-tuning prompts for domain generation."""

GENERATE_DOMAIN_PROMPT = """
You are an intelligent assistant that helps a human to analyze the information in a text document.
Given a sample text, help the user by assigning a descriptive domain that summarizes what the text is about.
Example domains are: "Social studies", "Algorithmic analysis", "Medical science", among others.

Text: {input_text}
Domain:"""

```

## Overview

**Module Description**: Fine-tuning prompts for domain generation.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

