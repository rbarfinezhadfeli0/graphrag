# Documentation: graphrag/config/models/umap_config.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 470 bytes

## Metadata

- **Path**: `graphrag/config/models/umap_config.py`
- **Extension**: `.py`
- **Lines**: 17
- **Characters**: 470

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Parameterization settings for the default configuration."""

from pydantic import BaseModel, Field

from graphrag.config.defaults import graphrag_config_defaults


class UmapConfig(BaseModel):
    """Configuration section for UMAP."""

    enabled: bool = Field(
        description="A flag indicating whether to enable UMAP.",
        default=graphrag_config_defaults.umap.enabled,
    )

```

## Overview

**Module Description**: Parameterization settings for the default configuration.

**Classes**: UmapConfig

**Key Imports**: graphrag.config.defaults, graphrag_config_defaults, pydantic, BaseModel

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

