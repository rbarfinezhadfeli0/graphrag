# Documentation: tests/verbs/test_create_final_documents.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1704 bytes

## Metadata

- **Path**: `tests/verbs/test_create_final_documents.py`
- **Extension**: `.py`
- **Lines**: 59
- **Characters**: 1704

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

from graphrag.config.create_graphrag_config import create_graphrag_config
from graphrag.data_model.schemas import DOCUMENTS_FINAL_COLUMNS
from graphrag.index.workflows.create_final_documents import (
    run_workflow,
)
from graphrag.utils.storage import load_table_from_storage

from .util import (
    DEFAULT_MODEL_CONFIG,
    compare_outputs,
    create_test_context,
    load_test_table,
    update_document_metadata,
)


async def test_create_final_documents():
    expected = load_test_table("documents")

    context = await create_test_context(
        storage=["text_units"],
    )

    config = create_graphrag_config({"models": DEFAULT_MODEL_CONFIG})

    await run_workflow(config, context)

    actual = await load_table_from_storage("documents", context.output_storage)

    compare_outputs(actual, expected)

    for column in DOCUMENTS_FINAL_COLUMNS:
        assert column in actual.columns


async def test_create_final_documents_with_metadata_column():
    context = await create_test_context(
        storage=["text_units"],
    )

    config = create_graphrag_config({"models": DEFAULT_MODEL_CONFIG})
    config.input.metadata = ["title"]

    # simulate the metadata construction during initial input loading
    await update_document_metadata(config.input.metadata, context)

    expected = await load_table_from_storage("documents", context.output_storage)

    await run_workflow(config, context)

    actual = await load_table_from_storage("documents", context.output_storage)

    compare_outputs(actual, expected)

    for column in DOCUMENTS_FINAL_COLUMNS:
        assert column in actual.columns

```

## Overview

**Public Functions**: test_create_final_documents_with_metadata_column, test_create_final_documents

**Key Imports**: DOCUMENTS_FINAL_COLUMNS, load_table_from_storage, graphrag.utils.storage, create_graphrag_config, graphrag.data_model.schemas, graphrag.index.workflows.create_final_documents, graphrag.config.create_graphrag_config

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

