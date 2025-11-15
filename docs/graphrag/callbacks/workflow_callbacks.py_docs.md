# Documentation: graphrag/callbacks/workflow_callbacks.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1243 bytes

## Metadata

- **Path**: `graphrag/callbacks/workflow_callbacks.py`
- **Extension**: `.py`
- **Lines**: 37
- **Characters**: 1243

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Collection of callbacks that can be used to monitor the workflow execution."""

from typing import Protocol

from graphrag.index.typing.pipeline_run_result import PipelineRunResult
from graphrag.logger.progress import Progress


class WorkflowCallbacks(Protocol):
    """
    A collection of callbacks that can be used to monitor the workflow execution.

    This base class is a "noop" implementation so that clients may implement just the callbacks they need.
    """

    def pipeline_start(self, names: list[str]) -> None:
        """Execute this callback to signal when the entire pipeline starts."""
        ...

    def pipeline_end(self, results: list[PipelineRunResult]) -> None:
        """Execute this callback to signal when the entire pipeline ends."""
        ...

    def workflow_start(self, name: str, instance: object) -> None:
        """Execute this callback when a workflow starts."""
        ...

    def workflow_end(self, name: str, instance: object) -> None:
        """Execute this callback when a workflow ends."""
        ...

    def progress(self, progress: Progress) -> None:
        """Handle when progress occurs."""
        ...

```

## Overview

**Module Description**: Collection of callbacks that can be used to monitor the workflow execution.

**Classes**: WorkflowCallbacks

**Public Functions**: pipeline_end, workflow_end, progress, pipeline_start, workflow_start

**Key Imports**: Progress, typing, PipelineRunResult, graphrag.index.typing.pipeline_run_result, Protocol, graphrag.logger.progress

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

