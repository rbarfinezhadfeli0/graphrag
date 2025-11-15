# Documentation: graphrag/index/text_splitting/check_token_limit.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 433 bytes

## Metadata

- **Path**: `graphrag/index/text_splitting/check_token_limit.py`
- **Extension**: `.py`
- **Lines**: 15
- **Characters**: 433

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Token limit method definition."""

from graphrag.index.text_splitting.text_splitting import TokenTextSplitter


def check_token_limit(text, max_token):
    """Check token limit."""
    text_splitter = TokenTextSplitter(chunk_size=max_token, chunk_overlap=0)
    docs = text_splitter.split_text(text)
    if len(docs) > 1:
        return 0
    return 1

```

## Overview

**Module Description**: Token limit method definition.

**Public Functions**: check_token_limit

**Key Imports**: graphrag.index.text_splitting.text_splitting, TokenTextSplitter

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

