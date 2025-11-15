# Documentation: graphrag/index/utils/string.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 601 bytes

## Metadata

- **Path**: `graphrag/index/utils/string.py`
- **Extension**: `.py`
- **Lines**: 19
- **Characters**: 601

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""String utilities."""

import html
import re
from typing import Any


def clean_str(input: Any) -> str:
    """Clean an input string by removing HTML escapes, control characters, and other unwanted characters."""
    # If we get non-string input, just give it back
    if not isinstance(input, str):
        return input

    result = html.unescape(input.strip())
    # https://stackoverflow.com/questions/4324790/removing-control-characters-from-a-string-in-python
    return re.sub(r"[\x00-\x1f\x7f-\x9f]", "", result)

```

## Overview

**Module Description**: String utilities.

**Public Functions**: clean_str

**Key Imports**: Any, html, re, typing

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

