# Documentation: tests/unit/indexing/input/test_txt_loader.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1839 bytes

## Metadata

- **Path**: `tests/unit/indexing/input/test_txt_loader.py`
- **Extension**: `.py`
- **Lines**: 51
- **Characters**: 1839

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

from graphrag.config.enums import InputFileType
from graphrag.config.models.input_config import InputConfig
from graphrag.config.models.storage_config import StorageConfig
from graphrag.index.input.factory import create_input
from graphrag.utils.api import create_storage_from_config


async def test_txt_loader_one_file():
    config = InputConfig(
        storage=StorageConfig(
            base_dir="tests/unit/indexing/input/data/one-txt",
        ),
        file_type=InputFileType.text,
        file_pattern=".*\\.txt$",
    )
    storage = create_storage_from_config(config.storage)
    documents = await create_input(config=config, storage=storage)
    assert documents.shape == (1, 4)
    assert documents["title"].iloc[0] == "input.txt"


async def test_txt_loader_one_file_with_metadata():
    config = InputConfig(
        storage=StorageConfig(
            base_dir="tests/unit/indexing/input/data/one-txt",
        ),
        file_type=InputFileType.text,
        file_pattern=".*\\.txt$",
        metadata=["title"],
    )
    storage = create_storage_from_config(config.storage)
    documents = await create_input(config=config, storage=storage)
    assert documents.shape == (1, 5)
    # unlike csv, we cannot set the title to anything other than the filename
    assert documents["metadata"][0] == {"title": "input.txt"}


async def test_txt_loader_multiple_files():
    config = InputConfig(
        storage=StorageConfig(
            base_dir="tests/unit/indexing/input/data/multiple-txts",
        ),
        file_type=InputFileType.text,
        file_pattern=".*\\.txt$",
    )
    storage = create_storage_from_config(config.storage)
    documents = await create_input(config=config, storage=storage)
    assert documents.shape == (2, 4)

```

## Overview

**Public Functions**: test_txt_loader_multiple_files, test_txt_loader_one_file, test_txt_loader_one_file_with_metadata

**Key Imports**: graphrag.utils.api, StorageConfig, create_storage_from_config, InputConfig, InputFileType, graphrag.config.models.input_config, graphrag.index.input.factory, create_input, graphrag.config.models.storage_config, graphrag.config.enums

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

