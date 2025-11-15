# Documentation: graphrag/config/models/prune_graph_config.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1600 bytes

## Metadata

- **Path**: `graphrag/config/models/prune_graph_config.py`
- **Extension**: `.py`
- **Lines**: 41
- **Characters**: 1600

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Parameterization settings for the default configuration."""

from pydantic import BaseModel, Field

from graphrag.config.defaults import graphrag_config_defaults


class PruneGraphConfig(BaseModel):
    """Configuration section for pruning graphs."""

    min_node_freq: int = Field(
        description="The minimum node frequency to allow.",
        default=graphrag_config_defaults.prune_graph.min_node_freq,
    )
    max_node_freq_std: float | None = Field(
        description="The maximum standard deviation of node frequency to allow.",
        default=graphrag_config_defaults.prune_graph.max_node_freq_std,
    )
    min_node_degree: int = Field(
        description="The minimum node degree to allow.",
        default=graphrag_config_defaults.prune_graph.min_node_degree,
    )
    max_node_degree_std: float | None = Field(
        description="The maximum standard deviation of node degree to allow.",
        default=graphrag_config_defaults.prune_graph.max_node_degree_std,
    )
    min_edge_weight_pct: float = Field(
        description="The minimum edge weight percentile to allow. Use e.g, `40` for 40%.",
        default=graphrag_config_defaults.prune_graph.min_edge_weight_pct,
    )
    remove_ego_nodes: bool = Field(
        description="Remove ego nodes.",
        default=graphrag_config_defaults.prune_graph.remove_ego_nodes,
    )
    lcc_only: bool = Field(
        description="Only use largest connected component.",
        default=graphrag_config_defaults.prune_graph.lcc_only,
    )

```

## Overview

**Module Description**: Parameterization settings for the default configuration.

**Classes**: PruneGraphConfig

**Key Imports**: graphrag.config.defaults, graphrag_config_defaults, pydantic, BaseModel

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

