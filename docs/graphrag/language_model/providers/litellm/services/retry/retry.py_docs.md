# Documentation: graphrag/language_model/providers/litellm/services/retry/retry.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 968 bytes

## Metadata

- **Path**: `graphrag/language_model/providers/litellm/services/retry/retry.py`
- **Extension**: `.py`
- **Lines**: 33
- **Characters**: 968

## Original Source

```py
# Copyright (c) 2025 Microsoft Corporation.
# Licensed under the MIT License

"""LiteLLM Retry Abstract Base Class."""

from abc import ABC, abstractmethod
from collections.abc import Awaitable, Callable
from typing import Any


class Retry(ABC):
    """LiteLLM Retry Abstract Base Class."""

    @abstractmethod
    def __init__(self, /, **kwargs: Any):
        msg = "Retry subclasses must implement the __init__ method."
        raise NotImplementedError(msg)

    @abstractmethod
    def retry(self, func: Callable[..., Any], **kwargs: Any) -> Any:
        """Retry a synchronous function."""
        msg = "Subclasses must implement this method"
        raise NotImplementedError(msg)

    @abstractmethod
    async def aretry(
        self,
        func: Callable[..., Awaitable[Any]],
        **kwargs: Any,
    ) -> Any:
        """Retry an asynchronous function."""
        msg = "Subclasses must implement this method"
        raise NotImplementedError(msg)

```

## Overview

**Module Description**: LiteLLM Retry Abstract Base Class.

**Classes**: Retry

**Public Functions**: aretry, retry

**Key Imports**: typing, ABC, abc, collections.abc, Awaitable, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

