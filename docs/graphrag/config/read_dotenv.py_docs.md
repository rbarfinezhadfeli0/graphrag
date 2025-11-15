# Documentation: graphrag/config/read_dotenv.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 696 bytes

## Metadata

- **Path**: `graphrag/config/read_dotenv.py`
- **Extension**: `.py`
- **Lines**: 25
- **Characters**: 696

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing the read_dotenv utility."""

import logging
import os
from pathlib import Path

from dotenv import dotenv_values

logger = logging.getLogger(__name__)


def read_dotenv(root: str) -> None:
    """Read a .env file in the given root path."""
    env_path = Path(root) / ".env"
    if env_path.exists():
        logger.info("Loading pipeline .env file")
        env_config = dotenv_values(f"{env_path}")
        for key, value in env_config.items():
            if key not in os.environ:
                os.environ[key] = value or ""
    else:
        logger.info("No .env file found at %s", root)

```

## Overview

**Module Description**: A module containing the read_dotenv utility.

**Public Functions**: read_dotenv

**Key Imports**: dotenv, dotenv_values, pathlib, os, Path, logging

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

