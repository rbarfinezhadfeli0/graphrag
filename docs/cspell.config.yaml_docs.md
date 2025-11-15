# Documentation: cspell.config.yaml
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 649 bytes

## Metadata

- **Path**: `cspell.config.yaml`
- **Extension**: `.yaml`
- **Lines**: 31
- **Characters**: 649

## Original Source

```yaml
$schema: https://raw.githubusercontent.com/streetsidesoftware/cspell/main/cspell.schema.json
version: "0.2"
allowCompoundWords: true
dictionaryDefinitions:
  - name: dictionary
    path: "./dictionary.txt"
    addWords: true
dictionaries:
  - dictionary
ignorePaths:
  - cspell.config.yaml
  - node_modules
  - _site
  - /project-words.txt
  - default_pipeline.yml
  - .turbo
  - output/
  - dist/
  - temp_azurite/
  - __pycache__
  - pyproject.toml
  - entity_extraction.txt
  - package.json
  - tests/fixtures/
  - examples_notebooks/inputs/
  - docs/examples_notebooks/inputs/
  - "*.csv"
  - "*.parquet"
  - "*.faiss"
  - "*.ipynb"
  - "*.log"

```

## Overview

YAML configuration file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

