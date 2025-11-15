# Documentation: scripts/semver-check.sh
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 363 bytes

## Metadata

- **Path**: `scripts/semver-check.sh`
- **Extension**: `.sh`
- **Lines**: 10
- **Characters**: 363

## Original Source

```sh
#!/bin/sh
changes=$(git diff --name-only origin/main)
has_change_doc=$(echo $changes | grep .semversioner/next-release)
has_impacting_changes=$(echo $changes | grep graphrag)

if [ "$has_impacting_changes" ] && [ -z "$has_change_doc" ]; then
    echo "Check failed. Run 'uv run semversioner add-change' to update the next release version"
    exit 1
fi
echo "OK"

```

## Overview

This is a .sh file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

