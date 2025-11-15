# Documentation: graphrag/prompt_tune/prompt/language.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 501 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/prompt/language.py`
- **Extension**: `.py`
- **Lines**: 12
- **Characters**: 501

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Fine-tuning prompts for language detection."""

DETECT_LANGUAGE_PROMPT = """
You are an intelligent assistant that helps a human to analyze the information in a text document.
Given a sample text, help the user by determining what's the primary language of the provided texts.
Examples are: "English", "Spanish", "Japanese", "Portuguese" among others. Reply ONLY with the language name.

Text: {input_text}
Language:"""

```

## Overview

**Module Description**: Fine-tuning prompts for language detection.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

