# Documentation: graphrag/language_model/events/base.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 455 bytes

## Metadata

- **Path**: `graphrag/language_model/events/base.py`
- **Extension**: `.py`
- **Lines**: 19
- **Characters**: 455

## Original Source

```py
# Copyright (c) 2025 Microsoft Corporation.
# Licensed under the MIT License

"""Base model events protocol."""

from typing import Any, Protocol


class ModelEventHandler(Protocol):
    """Protocol for Model event handling."""

    async def on_error(
        self,
        error: BaseException | None,
        traceback: str | None = None,
        arguments: dict[str, Any] | None = None,
    ) -> None:
        """Handle an model error."""
        ...

```

## Overview

**Module Description**: Base model events protocol.

**Classes**: ModelEventHandler

**Public Functions**: on_error

**Key Imports**: Any, typing

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

