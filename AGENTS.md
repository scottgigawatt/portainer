<!--
  Copyright 2026 Scott Gigawatt

  SPDX-License-Identifier: Apache-2.0

  AGENTS.md: Formatting conventions for portainer.
  -->

# Repository instructions

## Configuration style

Follow the repository’s `.editorconfig` for whitespace. Use two spaces per YAML nesting level, including GitHub Actions workflows. Keep language-specific editor settings aligned with these rules.

Preserve the file header, explanatory comments, section order, and spacing when editing configuration. In `.editorconfig`, place a plain-English purpose comment immediately above `root = true` and each settings block. Frame it with a bare `#` line above and below, and leave one blank line between blocks. Group matching settings when the comment explains every file type or exception it covers. When consolidating sections, retain the reasons documented in the original comments and compare the result with the pre-change file.
