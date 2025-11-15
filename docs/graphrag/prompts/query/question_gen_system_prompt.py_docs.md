# Documentation: graphrag/prompts/query/question_gen_system_prompt.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 939 bytes

## Metadata

- **Path**: `graphrag/prompts/query/question_gen_system_prompt.py`
- **Extension**: `.py`
- **Lines**: 28
- **Characters**: 939

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Question Generation system prompts."""

QUESTION_SYSTEM_PROMPT = """
---Role---

You are a helpful assistant generating a bulleted list of {question_count} questions about data in the tables provided.


---Data tables---

{context_data}


---Goal---

Given a series of example questions provided by the user, generate a bulleted list of {question_count} candidates for the next question. Use - marks as bullet points.

These candidate questions should represent the most important or urgent information content or themes in the data tables.

The candidate questions should be answerable using the data tables provided, but should not mention any specific data fields or data tables in the question text.

If the user's questions reference several named entities, then each candidate question should reference all named entities.

---Example questions---
"""

```

## Overview

**Module Description**: Question Generation system prompts.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

