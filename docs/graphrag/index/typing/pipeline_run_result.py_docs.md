# Documentation: graphrag/index/typing/pipeline_run_result.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 735 bytes

## Metadata

- **Path**: `graphrag/index/typing/pipeline_run_result.py`
- **Extension**: `.py`
- **Lines**: 22
- **Characters**: 735

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A module containing the PipelineRunResult class."""

from dataclasses import dataclass
from typing import Any

from graphrag.index.typing.state import PipelineState


@dataclass
class PipelineRunResult:
    """Pipeline run result class definition."""

    workflow: str
    """The name of the workflow that was executed."""
    result: Any | None
    """The result of the workflow function. This can be anything - we use it only for logging downstream, and expect each workflow function to write official outputs to the provided storage."""
    state: PipelineState
    """Ongoing pipeline context state object."""
    errors: list[BaseException] | None

```

## Overview

**Module Description**: A module containing the PipelineRunResult class.

**Classes**: PipelineRunResult

**Key Imports**: typing, dataclass, dataclasses, graphrag.index.typing.state, PipelineState, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

