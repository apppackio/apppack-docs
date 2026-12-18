---
title: "stacks - v5.20.0"
tags: [stacks]
---

# Version 5.20.0

**Released:** 2026-12-17

## Added

- **arm64 (Graviton) apps.** App and pipeline stacks have a new `Architecture` parameter (`x86_64` by default, or `arm64`). With `arm64`, your builds and containers run on AWS Graviton. `arm64` requires Fargate.

## Changed

- Faster app starts now work for arm64 and multi-architecture images too.
- `apppack db shell`, `db dump` and `db load` keep running on x86, even for arm64 apps.

---

[← Back to Changelog](../index.md)
