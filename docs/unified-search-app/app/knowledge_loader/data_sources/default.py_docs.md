# Documentation: unified-search-app/app/knowledge_loader/data_sources/default.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 549 bytes

## Metadata

- **Path**: `unified-search-app/app/knowledge_loader/data_sources/default.py`
- **Extension**: `.py`
- **Lines**: 20
- **Characters**: 549

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Data sources default module."""

import os

container_name = "data"
blob_container_name = os.getenv("BLOB_CONTAINER_NAME", container_name)
blob_account_name = os.getenv("BLOB_ACCOUNT_NAME")

local_data_root = os.getenv("DATA_ROOT")

LISTING_FILE = "listing.json"

if local_data_root is None and blob_account_name is None:
    error_message = (
        "Either DATA_ROOT or BLOB_ACCOUNT_NAME environment variable must be set."
    )
    raise ValueError(error_message)

```

## Overview

**Module Description**: Data sources default module.

**Key Imports**: os

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

