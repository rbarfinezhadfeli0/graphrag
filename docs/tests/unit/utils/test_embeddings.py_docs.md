# Documentation: tests/unit/utils/test_embeddings.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 627 bytes

## Metadata

- **Path**: `tests/unit/utils/test_embeddings.py`
- **Extension**: `.py`
- **Lines**: 21
- **Characters**: 627

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

import pytest

from graphrag.config.embeddings import create_index_name


def test_create_index_name():
    collection = create_index_name("default", "entity.title")
    assert collection == "default-entity-title"


def test_create_index_name_invalid_embedding_throws():
    with pytest.raises(KeyError):
        create_index_name("default", "invalid.name")


def test_create_index_name_invalid_embedding_does_not_throw():
    collection = create_index_name("default", "invalid.name", validate=False)
    assert collection == "default-invalid-name"

```

## Overview

**Public Functions**: test_create_index_name, test_create_index_name_invalid_embedding_throws, test_create_index_name_invalid_embedding_does_not_throw

**Key Imports**: graphrag.config.embeddings, create_index_name, pytest

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

