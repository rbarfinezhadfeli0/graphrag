# Documentation: tests/verbs/test_create_final_text_units.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1105 bytes

## Metadata

- **Path**: `tests/verbs/test_create_final_text_units.py`
- **Extension**: `.py`
- **Lines**: 41
- **Characters**: 1105

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

from graphrag.config.create_graphrag_config import create_graphrag_config
from graphrag.data_model.schemas import TEXT_UNITS_FINAL_COLUMNS
from graphrag.index.workflows.create_final_text_units import (
    run_workflow,
)
from graphrag.utils.storage import load_table_from_storage

from .util import (
    DEFAULT_MODEL_CONFIG,
    compare_outputs,
    create_test_context,
    load_test_table,
)


async def test_create_final_text_units():
    expected = load_test_table("text_units")

    context = await create_test_context(
        storage=[
            "text_units",
            "entities",
            "relationships",
            "covariates",
        ],
    )

    config = create_graphrag_config({"models": DEFAULT_MODEL_CONFIG})
    config.extract_claims.enabled = True

    await run_workflow(config, context)

    actual = await load_table_from_storage("text_units", context.output_storage)

    for column in TEXT_UNITS_FINAL_COLUMNS:
        assert column in actual.columns

    compare_outputs(actual, expected)

```

## Overview

**Public Functions**: test_create_final_text_units

**Key Imports**: load_table_from_storage, graphrag.index.workflows.create_final_text_units, graphrag.utils.storage, TEXT_UNITS_FINAL_COLUMNS, create_graphrag_config, graphrag.data_model.schemas, graphrag.config.create_graphrag_config

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

