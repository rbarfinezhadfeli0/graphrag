# Documentation: unified-search-app/app/data_config.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1363 bytes

## Metadata

- **Path**: `unified-search-app/app/data_config.py`
- **Extension**: `.py`
- **Lines**: 33
- **Characters**: 1363

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Data config module."""

# This file is used to store configurations for the graph-indexed data and the LLM/embeddings models used in the app.

# name of the table in the graph-indexed data where the communities are stored
communities_table = "output/communities"

# name of the table in the graph-indexed data where the community reports are stored
community_report_table = "output/community_reports"

# name of the table in the graph-indexed data where the entity embeddings are stored
entity_table = "output/entities"

# name of the table in the graph-indexed data where the entity relationships are stored
relationship_table = "output/relationships"

# name of the table in the graph-indexed data where the entity covariates are stored
covariate_table = "output/covariates"

# name of the table in the graph-indexed data where the text units are stored
text_unit_table = "output/text_units"

# default configurations for LLM's answer generation, used in all search types
# this should be adjusted based on the token limits of the LLM model being used
# The following setting is for gpt-4-1106-preview (i.e. gpt-4-turbo)
# For gpt-4 (token-limit = 8k), a good setting could be:
default_suggested_questions = 5

# default timeout for streamlit cache
default_ttl = 60 * 60 * 24 * 7

```

## Overview

**Module Description**: Data config module.

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

