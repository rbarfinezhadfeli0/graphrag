# Documentation: unified-search-app/Dockerfile
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 572 bytes

## Metadata

- **Path**: `unified-search-app/Dockerfile`
- **Extension**: ``
- **Lines**: 19
- **Characters**: 572

## Original Source

```text

# Copyright (c) Microsoft Corporation. All rights reserved.
# Dockerfile
# https://eng.ms/docs/more/containers-secure-supply-chain/approved-images
FROM mcr.microsoft.com/oryx/python:3.11

RUN curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
RUN apt-get update -y

# Install dependencies
WORKDIR ./
COPY . .
RUN curl -LsSf https://astral.sh/uv/install.sh | sh
ENV PATH="${PATH}:/root/.local/bin"
RUN uv sync --no-install-project

# Run application
EXPOSE 8501
ENTRYPOINT ["uv","run","poe","start_prod"]
```

## Overview

This is a text file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

