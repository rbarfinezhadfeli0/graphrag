# Documentation: graphrag/callbacks/noop_workflow_callbacks.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1094 bytes

## Metadata

- **Path**: `graphrag/callbacks/noop_workflow_callbacks.py`
- **Extension**: `.py`
- **Lines**: 27
- **Characters**: 1094

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""A no-op implementation of WorkflowCallbacks."""

from graphrag.callbacks.workflow_callbacks import WorkflowCallbacks
from graphrag.index.typing.pipeline_run_result import PipelineRunResult
from graphrag.logger.progress import Progress


class NoopWorkflowCallbacks(WorkflowCallbacks):
    """A no-op implementation of WorkflowCallbacks that logs all events to standard logging."""

    def pipeline_start(self, names: list[str]) -> None:
        """Execute this callback to signal when the entire pipeline starts."""

    def pipeline_end(self, results: list[PipelineRunResult]) -> None:
        """Execute this callback to signal when the entire pipeline ends."""

    def workflow_start(self, name: str, instance: object) -> None:
        """Execute this callback when a workflow starts."""

    def workflow_end(self, name: str, instance: object) -> None:
        """Execute this callback when a workflow ends."""

    def progress(self, progress: Progress) -> None:
        """Handle when progress occurs."""

```

## Overview

**Module Description**: A no-op implementation of WorkflowCallbacks.

**Classes**: NoopWorkflowCallbacks

**Public Functions**: pipeline_end, workflow_end, progress, pipeline_start, workflow_start

**Key Imports**: Progress, PipelineRunResult, WorkflowCallbacks, graphrag.index.typing.pipeline_run_result, graphrag.callbacks.workflow_callbacks, graphrag.logger.progress

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

