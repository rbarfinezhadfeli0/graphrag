# Documentation: tests/unit/config/fixtures/minimal_config_missing_env_var/settings.yaml
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 294 bytes

## Metadata

- **Path**: `tests/unit/config/fixtures/minimal_config_missing_env_var/settings.yaml`
- **Extension**: `.yaml`
- **Lines**: 11
- **Characters**: 294

## Original Source

```yaml
models:
  default_chat_model:
    api_key: ${SOME_NON_EXISTENT_ENV_VAR}
    type: chat
    model_provider: openai
    model: gpt-4-turbo-preview
  default_embedding_model:
    api_key: ${SOME_NON_EXISTENT_ENV_VAR}
    type: embedding
    model_provider: openai
    model: text-embedding-3-small
```

## Overview

YAML configuration file.

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

