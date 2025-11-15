# Documentation: graphrag/index/utils/dicts.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 708 bytes

## Metadata

- **Path**: `graphrag/index/utils/dicts.py`
- **Extension**: `.py`
- **Lines**: 22
- **Characters**: 708

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A utility module containing methods for inspecting and verifying dictionary types."""


def dict_has_keys_with_types(
    data: dict, expected_fields: list[tuple[str, type]], inplace: bool = False
) -> bool:
    """Return True if the given dictionary has the given keys with the given types."""
    for field, field_type in expected_fields:
        if field not in data:
            return False

        value = data[field]
        try:
            cast_value = field_type(value)
            if inplace:
                data[field] = cast_value
        except (TypeError, ValueError):
            return False
    return True

```

## Overview

**Module Description**: A utility module containing methods for inspecting and verifying dictionary types.

**Public Functions**: dict_has_keys_with_types

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

