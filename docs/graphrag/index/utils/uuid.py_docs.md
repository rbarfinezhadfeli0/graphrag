# Documentation: graphrag/index/utils/uuid.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 346 bytes

## Metadata

- **Path**: `graphrag/index/utils/uuid.py`
- **Extension**: `.py`
- **Lines**: 14
- **Characters**: 346

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""UUID utilities."""

import uuid
from random import Random, getrandbits


def gen_uuid(rd: Random | None = None):
    """Generate a random UUID v4."""
    return uuid.UUID(
        int=rd.getrandbits(128) if rd is not None else getrandbits(128), version=4
    ).hex

```

## Overview

**Module Description**: UUID utilities.

**Public Functions**: gen_uuid

**Key Imports**: random, Random, uuid

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

