---
title: "control-plane - v5.0.0"
tags: [control-plane]
---

# Version 5.0.0

**Released:** 2026-12-10

## Fixed

- Deploying an autoscaled app no longer reduces its process count to the minimum.
- Fixed GitHub deployment status updates failing for some apps.
- Review app `pre_destroy_command` settings are now recognized and kept in sync
    with your latest code and config.
- Review apps can start without an `apppack.toml` or `app.json` file.
- Fixed deployment failures with newer app templates.

---

[← Back to Changelog](../index.md)
