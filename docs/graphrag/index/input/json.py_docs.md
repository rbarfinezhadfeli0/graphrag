# Documentation: graphrag/index/input/json.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1523 bytes

## Metadata

- **Path**: `graphrag/index/input/json.py`
- **Extension**: `.py`
- **Lines**: 47
- **Characters**: 1523

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing load method definition."""

import json
import logging

import pandas as pd

from graphrag.config.models.input_config import InputConfig
from graphrag.index.input.util import load_files, process_data_columns
from graphrag.storage.pipeline_storage import PipelineStorage

logger = logging.getLogger(__name__)


async def load_json(
    config: InputConfig,
    storage: PipelineStorage,
) -> pd.DataFrame:
    """Load json inputs from a directory."""
    logger.info("Loading json files from %s", config.storage.base_dir)

    async def load_file(path: str, group: dict | None) -> pd.DataFrame:
        if group is None:
            group = {}
        text = await storage.get(path, encoding=config.encoding)
        as_json = json.loads(text)
        # json file could just be a single object, or an array of objects
        rows = as_json if isinstance(as_json, list) else [as_json]
        data = pd.DataFrame(rows)

        additional_keys = group.keys()
        if len(additional_keys) > 0:
            data[[*additional_keys]] = data.apply(
                lambda _row: pd.Series([group[key] for key in additional_keys]), axis=1
            )

        data = process_data_columns(data, config, path)

        creation_date = await storage.get_creation_date(path)
        data["creation_date"] = data.apply(lambda _: creation_date, axis=1)

        return data

    return await load_files(load_file, config, storage)

```

## Overview

**Module Description**: A module containing load method definition.

**Public Functions**: load_file, load_json

**Key Imports**: graphrag.index.input.util, PipelineStorage, InputConfig, graphrag.config.models.input_config, json, a, graphrag.storage.pipeline_storage, pandas, logging, load_files

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

