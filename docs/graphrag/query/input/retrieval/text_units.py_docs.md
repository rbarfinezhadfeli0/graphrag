# Documentation: graphrag/query/input/retrieval/text_units.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1727 bytes

## Metadata

- **Path**: `graphrag/query/input/retrieval/text_units.py`
- **Extension**: `.py`
- **Lines**: 53
- **Characters**: 1727

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Util functions to retrieve text units from a collection."""

from typing import Any, cast

import pandas as pd

from graphrag.data_model.entity import Entity
from graphrag.data_model.text_unit import TextUnit


def get_candidate_text_units(
    selected_entities: list[Entity],
    text_units: list[TextUnit],
) -> pd.DataFrame:
    """Get all text units that are associated to selected entities."""
    selected_text_ids = [
        entity.text_unit_ids for entity in selected_entities if entity.text_unit_ids
    ]
    selected_text_ids = [item for sublist in selected_text_ids for item in sublist]
    selected_text_units = [unit for unit in text_units if unit.id in selected_text_ids]
    return to_text_unit_dataframe(selected_text_units)


def to_text_unit_dataframe(text_units: list[TextUnit]) -> pd.DataFrame:
    """Convert a list of text units to a pandas dataframe."""
    if len(text_units) == 0:
        return pd.DataFrame()

    # add header
    header = ["id", "text"]
    attribute_cols = (
        list(text_units[0].attributes.keys()) if text_units[0].attributes else []
    )
    attribute_cols = [col for col in attribute_cols if col not in header]
    header.extend(attribute_cols)

    records = []
    for unit in text_units:
        new_record = [
            unit.short_id,
            unit.text,
            *[
                str(unit.attributes.get(field, ""))
                if unit.attributes and unit.attributes.get(field)
                else ""
                for field in attribute_cols
            ],
        ]
        records.append(new_record)
    return pd.DataFrame(records, columns=cast("Any", header))

```

## Overview

**Module Description**: Util functions to retrieve text units from a collection.

**Public Functions**: get_candidate_text_units, to_text_unit_dataframe

**Key Imports**: typing, a, graphrag.data_model.entity, graphrag.data_model.text_unit, Entity, TextUnit, pandas, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

