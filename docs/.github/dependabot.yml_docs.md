# Documentation: .github/dependabot.yml
**File Type**: text
**Last Modified**: 2025-11-15T12:43:20
**Size**: 794 bytes

## Metadata

- **Path**: `.github/dependabot.yml`
- **Extension**: `.yml`
- **Lines**: 15
- **Characters**: 794

## Original Source

```yml
# To get started with Dependabot version updates, you'll need to specify which
# package ecosystems to update and where the package manifests are located.
# Please see the documentation for all configuration options:
# https://docs.github.com/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file
version: 2
updates:
  - package-ecosystem: "pip" # See documentation for possible values
    directory: "/" # Location of package manifests
    schedule:
      interval: "weekly"
  - package-ecosystem: "github-actions"
    # Workflow files stored in the default location of `.github/workflows`. (You don't need to specify `/.github/workflows` for `directory`. You can use `directory: "/"`.)
    directory: "/"
    schedule:
      interval: "weekly"

```

## Overview

YAML configuration file.

## Notes

### Performance

*Analysis pending*

### Security

No obvious security concerns detected.

