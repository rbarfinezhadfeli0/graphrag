# Documentation: unified-search-app/pyproject.toml
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 978 bytes

## Metadata

- **Path**: `unified-search-app/pyproject.toml`
- **Extension**: `.toml`
- **Lines**: 45
- **Characters**: 978

## Original Source

```toml
[project]
name = "unified-copilot"
version = "1.0.0"
description = ""
authors = [
    {name = "GraphRAG team"},
]
readme = "README.md"
requires-python = ">=3.10,<3.12"

dependencies = [
    "streamlit==1.43.0",
    "azure-search-documents>=11.4.0",
    "azure-storage-blob>=12.20.0",
    "azure-identity>=1.16.0",
    "graphrag==2.0.0",
    "altair>=5.3.0",
    "streamlit-agraph>=0.0.45",
    "st-tabs>=0.1.1",
    "spacy>=3.8.4,<4.0.0",
]

[project.optional-dependencies]
dev = [
    "poethepoet>=0.26.1",
    "ipykernel>=6.29.4",
    "pyright>=1.1.349",
    "ruff>=0.4.7",
]

[build-system]
requires = ["setuptools>=64", "wheel"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
include = ["app*"]
exclude = ["images*"]

[tool.poe.tasks]
start = "streamlit run app/home_page.py"
start_prod = "streamlit run app/home_page.py --server.port=8501 --server.address=0.0.0.0"

[tool.pyright]
include = ["app"]
exclude = ["**/node_modules", "**/__pycache__"]

```

## Overview

This is a .toml file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

