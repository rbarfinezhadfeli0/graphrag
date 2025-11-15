# Documentation: graphrag/query/input/retrieval/covariates.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1747 bytes

## Metadata

- **Path**: `graphrag/query/input/retrieval/covariates.py`
- **Extension**: `.py`
- **Lines**: 53
- **Characters**: 1747

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Util functions to retrieve covariates from a collection."""

from typing import Any, cast

import pandas as pd

from graphrag.data_model.covariate import Covariate
from graphrag.data_model.entity import Entity


def get_candidate_covariates(
    selected_entities: list[Entity],
    covariates: list[Covariate],
) -> list[Covariate]:
    """Get all covariates that are related to selected entities."""
    selected_entity_names = [entity.title for entity in selected_entities]
    return [
        covariate
        for covariate in covariates
        if covariate.subject_id in selected_entity_names
    ]


def to_covariate_dataframe(covariates: list[Covariate]) -> pd.DataFrame:
    """Convert a list of covariates to a pandas dataframe."""
    if len(covariates) == 0:
        return pd.DataFrame()

    # add header
    header = ["id", "entity"]
    attributes = covariates[0].attributes or {} if len(covariates) > 0 else {}
    attribute_cols = list(attributes.keys()) if len(covariates) > 0 else []
    attribute_cols = [col for col in attribute_cols if col not in header]
    header.extend(attribute_cols)

    records = []
    for covariate in covariates:
        new_record = [
            covariate.short_id if covariate.short_id else "",
            covariate.subject_id,
        ]
        for field in attribute_cols:
            field_value = (
                str(covariate.attributes.get(field))
                if covariate.attributes and covariate.attributes.get(field)
                else ""
            )
            new_record.append(field_value)
        records.append(new_record)
    return pd.DataFrame(records, columns=cast("Any", header))

```

## Overview

**Module Description**: Util functions to retrieve covariates from a collection.

**Public Functions**: to_covariate_dataframe, get_candidate_covariates

**Key Imports**: typing, Covariate, a, graphrag.data_model.entity, graphrag.data_model.covariate, Entity, pandas, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

