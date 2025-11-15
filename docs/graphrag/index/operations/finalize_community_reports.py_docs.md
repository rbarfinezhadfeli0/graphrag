# Documentation: graphrag/index/operations/finalize_community_reports.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 993 bytes

## Metadata

- **Path**: `graphrag/index/operations/finalize_community_reports.py`
- **Extension**: `.py`
- **Lines**: 33
- **Characters**: 993

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""All the steps to transform final entities."""

from uuid import uuid4

import pandas as pd

from graphrag.data_model.schemas import COMMUNITY_REPORTS_FINAL_COLUMNS


def finalize_community_reports(
    reports: pd.DataFrame,
    communities: pd.DataFrame,
) -> pd.DataFrame:
    """All the steps to transform final community reports."""
    # Merge with communities to add shared fields
    community_reports = reports.merge(
        communities.loc[:, ["community", "parent", "children", "size", "period"]],
        on="community",
        how="left",
        copy=False,
    )

    community_reports["community"] = community_reports["community"].astype(int)
    community_reports["human_readable_id"] = community_reports["community"]
    community_reports["id"] = [uuid4().hex for _ in range(len(community_reports))]

    return community_reports.loc[
        :,
        COMMUNITY_REPORTS_FINAL_COLUMNS,
    ]

```

## Overview

**Module Description**: All the steps to transform final entities.

**Public Functions**: finalize_community_reports

**Key Imports**: COMMUNITY_REPORTS_FINAL_COLUMNS, uuid4, graphrag.data_model.schemas, uuid, pandas

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

