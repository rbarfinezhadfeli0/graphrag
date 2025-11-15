# Documentation: tests/unit/indexing/test_init_content.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1035 bytes

## Metadata

- **Path**: `tests/unit/indexing/test_init_content.py`
- **Extension**: `.py`
- **Lines**: 31
- **Characters**: 1035

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

import re
from typing import Any, cast

import yaml

from graphrag.config.create_graphrag_config import create_graphrag_config
from graphrag.config.init_content import INIT_YAML
from graphrag.config.models.graph_rag_config import GraphRagConfig


def test_init_yaml():
    data = yaml.load(INIT_YAML, Loader=yaml.FullLoader)
    config = create_graphrag_config(data)
    GraphRagConfig.model_validate(config, strict=True)


def test_init_yaml_uncommented():
    lines = INIT_YAML.splitlines()
    lines = [line for line in lines if "##" not in line]

    def uncomment_line(line: str) -> str:
        leading_whitespace = cast("Any", re.search(r"^(\s*)", line)).group(1)
        return re.sub(r"^\s*# ", leading_whitespace, line, count=1)

    content = "\n".join([uncomment_line(line) for line in lines])
    data = yaml.load(content, Loader=yaml.FullLoader)
    config = create_graphrag_config(data)
    GraphRagConfig.model_validate(config, strict=True)

```

## Overview

**Public Functions**: test_init_yaml_uncommented, uncomment_line, test_init_yaml

**Key Imports**: graphrag.config.init_content, graphrag.config.create_graphrag_config, typing, INIT_YAML, graphrag.config.models.graph_rag_config, re, create_graphrag_config, GraphRagConfig, yaml, Any

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

