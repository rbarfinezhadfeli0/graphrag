# Documentation: tests/verbs/test_create_community_reports.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 2522 bytes

## Metadata

- **Path**: `tests/verbs/test_create_community_reports.py`
- **Extension**: `.py`
- **Lines**: 81
- **Characters**: 2522

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License


from graphrag.config.create_graphrag_config import create_graphrag_config
from graphrag.config.enums import ModelType
from graphrag.data_model.schemas import COMMUNITY_REPORTS_FINAL_COLUMNS
from graphrag.index.operations.summarize_communities.community_reports_extractor import (
    CommunityReportResponse,
    FindingModel,
)
from graphrag.index.workflows.create_community_reports import (
    run_workflow,
)
from graphrag.utils.storage import load_table_from_storage

from .util import (
    DEFAULT_MODEL_CONFIG,
    compare_outputs,
    create_test_context,
    load_test_table,
)

MOCK_RESPONSES = [
    CommunityReportResponse(
        title="<report_title>",
        summary="<executive_summary>",
        rating=2,
        rating_explanation="<rating_explanation>",
        findings=[
            FindingModel(
                summary="<insight_1_summary>", explanation="<insight_1_explanation"
            ),
            FindingModel(
                summary="<insight_2_summary>", explanation="<insight_2_explanation"
            ),
        ],
    )
]


async def test_create_community_reports():
    expected = load_test_table("community_reports")

    context = await create_test_context(
        storage=[
            "covariates",
            "relationships",
            "entities",
            "communities",
        ]
    )

    config = create_graphrag_config({"models": DEFAULT_MODEL_CONFIG})
    llm_settings = config.get_language_model_config(
        config.community_reports.model_id
    ).model_dump()
    llm_settings["type"] = ModelType.MockChat
    llm_settings["responses"] = MOCK_RESPONSES
    llm_settings["parse_json"] = True
    config.community_reports.strategy = {
        "type": "graph_intelligence",
        "llm": llm_settings,
        "graph_prompt": "",
    }

    await run_workflow(config, context)

    actual = await load_table_from_storage("community_reports", context.output_storage)

    assert len(actual.columns) == len(expected.columns)

    # only assert a couple of columns that are not mock - most of this table is LLM-generated
    compare_outputs(actual, expected, columns=["community", "level"])

    # assert a handful of mock data items to confirm they get put in the right spot
    assert actual["rank"][:1][0] == 2
    assert actual["rating_explanation"][:1][0] == "<rating_explanation>"

    for column in COMMUNITY_REPORTS_FINAL_COLUMNS:
        assert column in actual.columns

```

## Overview

**Public Functions**: test_create_community_reports

**Key Imports**: ModelType, load_table_from_storage, graphrag.index.workflows.create_community_reports, COMMUNITY_REPORTS_FINAL_COLUMNS, graphrag.utils.storage, create_graphrag_config, graphrag.data_model.schemas, graphrag.config.enums, graphrag.index.operations.summarize_communities.community_reports_extractor, graphrag.config.create_graphrag_config

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

