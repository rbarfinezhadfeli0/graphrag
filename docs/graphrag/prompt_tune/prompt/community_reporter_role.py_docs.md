# Documentation: graphrag/prompt_tune/prompt/community_reporter_role.py
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 1001 bytes

## Metadata

- **Path**: `graphrag/prompt_tune/prompt/community_reporter_role.py`
- **Extension**: `.py`
- **Lines**: 20
- **Characters**: 1001

## Original Source

```py
# Copyright (c) 2024 Microsoft Corporation.
# Licensed under the MIT License

"""Fine-tuning prompts for community reporter role generation."""

GENERATE_COMMUNITY_REPORTER_ROLE_PROMPT = """
{persona}
Given a sample text, help the user by creating a role definition that will be tasked with community analysis.
Take a look at this example, determine its key parts, and using the domain provided and your expertise, create a new role definition for the provided inputs that follows the same pattern as the example.
Remember, your output should look just like the provided example in structure and content.

Example:
A technologist reporter that is analyzing Kevin Scott's "Behind the Tech Podcast", given a list of entities
that belong to the community as well as their relationships and optional associated claims.
The report will be used to inform decision-makers about significant developments associated with the community and their potential impact.


Domain: {domain}
Text: {input_text}
Role:"""

```

## Overview

**Module Description**: Fine-tuning prompts for community reporter role generation.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

