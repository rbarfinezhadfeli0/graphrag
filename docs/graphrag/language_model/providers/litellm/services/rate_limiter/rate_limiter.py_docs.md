# Documentation: graphrag/language_model/providers/litellm/services/rate_limiter/rate_limiter.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 897 bytes

## Metadata

- **Path**: `graphrag/language_model/providers/litellm/services/rate_limiter/rate_limiter.py`
- **Extension**: `.py`
- **Lines**: 37
- **Characters**: 897

## Original Source

```py
# Copyright (c) 2025 Microsoft Corporation.
# Licensed under the MIT License

"""LiteLLM Rate Limiter."""

from abc import ABC, abstractmethod
from collections.abc import Iterator
from contextlib import contextmanager
from typing import Any


class RateLimiter(ABC):
    """Abstract base class for rate limiters."""

    @abstractmethod
    def __init__(
        self,
        /,
        **kwargs: Any,
    ) -> None: ...

    @abstractmethod
    @contextmanager
    def acquire(self, *, token_count: int) -> Iterator[None]:
        """
        Acquire Rate Limiter.

        Args
        ----
            token_count: The estimated number of tokens for the current request.

        Yields
        ------
            None: This context manager does not return any value.
        """
        msg = "RateLimiter subclasses must implement the acquire method."
        raise NotImplementedError(msg)

```

## Overview

**Module Description**: LiteLLM Rate Limiter.

**Classes**: RateLimiter

**Public Functions**: acquire

**Key Imports**: Iterator, ABC, typing, contextmanager, abc, collections.abc, contextlib, Any

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

