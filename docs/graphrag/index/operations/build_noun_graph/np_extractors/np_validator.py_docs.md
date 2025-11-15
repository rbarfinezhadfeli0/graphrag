# Documentation: graphrag/index/operations/build_noun_graph/np_extractors/np_validator.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 853 bytes

## Metadata

- **Path**: `graphrag/index/operations/build_noun_graph/np_extractors/np_validator.py`
- **Extension**: `.py`
- **Lines**: 25
- **Characters**: 853

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Util functions to tag noun phrases for filtering."""


def is_compound(tokens: list[str]) -> bool:
    """List of tokens forms a compound noun phrase."""
    return any(
        "-" in token and len(token.strip()) > 1 and len(token.strip().split("-")) > 1
        for token in tokens
    )


def has_valid_token_length(tokens: list[str], max_length: int) -> bool:
    """Check if all tokens have valid length."""
    return all(len(token) <= max_length for token in tokens)


def is_valid_entity(entity: tuple[str, str], tokens: list[str]) -> bool:
    """Check if the entity is valid."""
    return (entity[1] not in ["CARDINAL", "ORDINAL"] and len(tokens) > 0) or (
        entity[1] in ["CARDINAL", "ORDINAL"]
        and (len(tokens) > 1 or is_compound(tokens))
    )

```

## Overview

**Module Description**: Util functions to tag noun phrases for filtering.

**Public Functions**: has_valid_token_length, is_valid_entity, is_compound

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

