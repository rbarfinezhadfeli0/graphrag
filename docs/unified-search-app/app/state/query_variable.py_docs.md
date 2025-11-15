# Documentation: unified-search-app/app/state/query_variable.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1349 bytes

## Metadata

- **Path**: `unified-search-app/app/state/query_variable.py`
- **Extension**: `.py`
- **Lines**: 45
- **Characters**: 1349

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Query variable module."""

from typing import Any

import streamlit as st


class QueryVariable:
    """
    Manage reading and writing variables from the URL query string.

    We handle translation between string values and bools, accounting for always-lowercase URLs to avoid case issues.
    Note that all variables are managed via session state to account for widgets that auto-read.
    We just push them up to the query to keep it updated.
    """

    def __init__(self, key: str, default: Any | None):
        """Init method definition."""
        self._key = key
        val = st.query_params[key].lower() if key in st.query_params else default
        if val == "true":
            val = True
        elif val == "false":
            val = False
        if key not in st.session_state:
            st.session_state[key] = val

    @property
    def key(self) -> str:
        """Key property definition."""
        return self._key

    @property
    def value(self) -> Any:
        """Value property definition."""
        return st.session_state[self._key]

    @value.setter
    def value(self, value: Any) -> None:
        """Value setter definition."""
        st.session_state[self._key] = value
        st.query_params[self._key] = f"{value}".lower()

```

## Overview

**Module Description**: Query variable module.

**Classes**: QueryVariable

**Public Functions**: value, key

**Key Imports**: the, Any, streamlit, typing

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

