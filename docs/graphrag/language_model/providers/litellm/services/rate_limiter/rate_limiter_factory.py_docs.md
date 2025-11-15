# Documentation: graphrag/language_model/providers/litellm/services/rate_limiter/rate_limiter_factory.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 674 bytes

## Metadata

- **Path**: `graphrag/language_model/providers/litellm/services/rate_limiter/rate_limiter_factory.py`
- **Extension**: `.py`
- **Lines**: 22
- **Characters**: 674

## Original Source

```py
# Copyright (c) 2025 Microsoft Corporation.
# Licensed under the MIT License

"""LiteLLM Rate Limiter Factory."""

from graphrag.config.defaults import DEFAULT_RATE_LIMITER_SERVICES
from graphrag.factory.factory import Factory
from graphrag.language_model.providers.litellm.services.rate_limiter.rate_limiter import (
    RateLimiter,
)


class RateLimiterFactory(Factory[RateLimiter]):
    """Singleton factory for creating rate limiter services."""


rate_limiter_factory = RateLimiterFactory()

for service_name, service_cls in DEFAULT_RATE_LIMITER_SERVICES.items():
    rate_limiter_factory.register(
        strategy=service_name, service_initializer=service_cls
    )

```

## Overview

**Module Description**: LiteLLM Rate Limiter Factory.

**Classes**: RateLimiterFactory

**Key Imports**: graphrag.language_model.providers.litellm.services.rate_limiter.rate_limiter, DEFAULT_RATE_LIMITER_SERVICES, graphrag.factory.factory, graphrag.config.defaults, Factory

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

