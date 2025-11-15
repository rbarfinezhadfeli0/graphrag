# Documentation: graphrag/index/utils/hashing.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 442 bytes

## Metadata

- **Path**: `graphrag/index/utils/hashing.py`
- **Extension**: `.py`
- **Lines**: 14
- **Characters**: 442

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Hashing utilities."""

from collections.abc import Iterable
from hashlib import sha512
from typing import Any


def gen_sha512_hash(item: dict[str, Any], hashcode: Iterable[str]):
    """Generate a SHA512 hash."""
    hashed = "".join([str(item[column]) for column in hashcode])
    return f"{sha512(hashed.encode('utf-8'), usedforsecurity=False).hexdigest()}"

```

## Overview

**Module Description**: Hashing utilities.

**Public Functions**: gen_sha512_hash

**Key Imports**: Iterable, sha512, typing, collections.abc, hashlib, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

