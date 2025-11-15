# Documentation: graphrag/prompts/query/global_search_knowledge_system_prompt.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 403 bytes

## Metadata

- **Path**: `graphrag/prompts/query/global_search_knowledge_system_prompt.py`
- **Extension**: `.py`
- **Lines**: 9
- **Characters**: 403

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Global Search system prompts."""

GENERAL_KNOWLEDGE_INSTRUCTION = """
The response may also include relevant real-world knowledge outside the dataset, but it must be explicitly annotated with a verification tag [LLM: verify]. For example:
"This is an example sentence supported by real-world knowledge [LLM: verify]."
"""

```

## Overview

**Module Description**: Global Search system prompts.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

