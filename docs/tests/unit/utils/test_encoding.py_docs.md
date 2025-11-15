# Documentation: tests/unit/utils/test_encoding.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 492 bytes

## Metadata

- **Path**: `tests/unit/utils/test_encoding.py`
- **Extension**: `.py`
- **Lines**: 18
- **Characters**: 492

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

from graphrag.tokenizer.get_tokenizer import get_tokenizer


def test_encode_basic():
    tokenizer = get_tokenizer()
    result = tokenizer.encode("abc def")

    assert result == [13997, 711], "Encoding failed to return expected tokens"


def test_num_tokens_empty_input():
    tokenizer = get_tokenizer()
    result = len(tokenizer.encode(""))

    assert result == 0, "Token count for empty input should be 0"

```

## Overview

**Public Functions**: test_num_tokens_empty_input, test_encode_basic

**Key Imports**: graphrag.tokenizer.get_tokenizer, get_tokenizer

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

