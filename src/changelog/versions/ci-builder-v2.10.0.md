---
title: "ci-builder - v2.10.0"
tags: [ci-builder]
---

# Version 2.10.0

**Released:** 2026-12-15

## Added

- **Graviton builds.** Builds now run on arm64 (Graviton) as well as x86, so apps that run on Graviton are built natively for it.
- If a buildpack app on Graviton uses a builder without arm64 support, such as `heroku/builder:22`, the build stops right away and tells you to switch to `heroku/builder:24`.

---

[← Back to Changelog](../index.md)
