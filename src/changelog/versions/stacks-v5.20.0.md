---
title: "stacks - v5.20.0"
tags: [stacks]
---

# Version 5.20.0

**Released:** 2026-12-17

## Added

- `Architecture` parameter on app and pipeline stacks (`x86_64` default, `arm64`). With `arm64`, builds run on ARM CodeBuild and Fargate tasks run on ARM64. `arm64` requires Fargate.

## Changed

- SOCI index generator updated to v0.2.0, which builds the index for the image's own platform, so multi-arch and arm64 images get the right index.
- Database shell (dbutils) tasks are pinned to `X86_64`, since that image is amd64-only.

---

[← Back to Changelog](../index.md)
