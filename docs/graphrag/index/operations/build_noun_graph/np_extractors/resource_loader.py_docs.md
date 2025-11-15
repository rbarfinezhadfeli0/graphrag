# Documentation: graphrag/index/operations/build_noun_graph/np_extractors/resource_loader.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 969 bytes

## Metadata

- **Path**: `graphrag/index/operations/build_noun_graph/np_extractors/resource_loader.py`
- **Extension**: `.py`
- **Lines**: 38
- **Characters**: 969

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Util functions needed for nltk-based noun-phrase extractors (i.e. TextBlob)."""

import nltk


def download_if_not_exists(resource_name) -> bool:
    """Download nltk resources if they haven't been already."""
    # look under all possible categories
    root_categories = [
        "corpora",
        "tokenizers",
        "taggers",
        "chunkers",
        "classifiers",
        "stemmers",
        "stopwords",
        "languages",
        "frequent",
        "gate",
        "models",
        "mt",
        "sentiment",
        "similarity",
    ]
    for category in root_categories:
        try:
            # if found, stop looking and avoid downloading
            nltk.find(f"{category}/{resource_name}")
            return True  # noqa: TRY300
        except LookupError:
            continue

    # is not found, download
    nltk.download(resource_name)
    return False

```

## Overview

**Module Description**: Util functions needed for nltk-based noun-phrase extractors (i.e. TextBlob).

**Public Functions**: download_if_not_exists

**Key Imports**: nltk

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

