# Documentation: graphrag/language_model/providers/litellm/services/retry/retry_factory.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 571 bytes

## Metadata

- **Path**: `graphrag/language_model/providers/litellm/services/retry/retry_factory.py`
- **Extension**: `.py`
- **Lines**: 18
- **Characters**: 571

## Original Source

```py
# Copyright (c) 2025 Microsoft Corporation.
# Licensed under the MIT License

"""LiteLLM Retry Factory."""

from graphrag.config.defaults import DEFAULT_RETRY_SERVICES
from graphrag.factory.factory import Factory
from graphrag.language_model.providers.litellm.services.retry.retry import Retry


class RetryFactory(Factory[Retry]):
    """Singleton factory for creating retry services."""


retry_factory = RetryFactory()

for service_name, service_cls in DEFAULT_RETRY_SERVICES.items():
    retry_factory.register(strategy=service_name, service_initializer=service_cls)

```

## Overview

**Module Description**: LiteLLM Retry Factory.

**Classes**: RetryFactory

**Key Imports**: graphrag.language_model.providers.litellm.services.retry.retry, Retry, graphrag.factory.factory, graphrag.config.defaults, Factory, DEFAULT_RETRY_SERVICES

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

