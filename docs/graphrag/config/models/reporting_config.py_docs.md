# Documentation: graphrag/config/models/reporting_config.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1238 bytes

## Metadata

- **Path**: `graphrag/config/models/reporting_config.py`
- **Extension**: `.py`
- **Lines**: 34
- **Characters**: 1238

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Parameterization settings for the default configuration."""

from pydantic import BaseModel, Field

from graphrag.config.defaults import graphrag_config_defaults
from graphrag.config.enums import ReportingType


class ReportingConfig(BaseModel):
    """The default configuration section for Reporting."""

    type: ReportingType | str = Field(
        description="The reporting type to use.",
        default=graphrag_config_defaults.reporting.type,
    )
    base_dir: str = Field(
        description="The base directory for reporting.",
        default=graphrag_config_defaults.reporting.base_dir,
    )
    connection_string: str | None = Field(
        description="The reporting connection string to use.",
        default=graphrag_config_defaults.reporting.connection_string,
    )
    container_name: str | None = Field(
        description="The reporting container name to use.",
        default=graphrag_config_defaults.reporting.container_name,
    )
    storage_account_blob_url: str | None = Field(
        description="The storage account blob url to use.",
        default=graphrag_config_defaults.reporting.storage_account_blob_url,
    )

```

## Overview

**Module Description**: Parameterization settings for the default configuration.

**Classes**: ReportingConfig

**Key Imports**: graphrag_config_defaults, ReportingType, pydantic, BaseModel, graphrag.config.enums, graphrag.config.defaults

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

