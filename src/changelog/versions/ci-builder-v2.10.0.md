---
title: "ci-builder - v2.10.0"
tags: [ci-builder]
---

# Version 2.10.0

**Released:** 2026-12-15

## Added

- The image is published for both `linux/amd64` and `linux/arm64`.
- Buildpack builds on arm64 stop early with a clear message when the builder has no arm64 image (e.g. `heroku/builder:22`; use `heroku-24`).
- The SOCI index generator is told which platform was built.

## Changed

- Releases publish to `:builder-canary`. `:builder` is moved separately by the Promote workflow, after testing.

---

[← Back to Changelog](../index.md)
