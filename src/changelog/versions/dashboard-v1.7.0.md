---
title: "dashboard - v1.7.0"
tags: [dashboard]
---

# Version 1.7.0

**Released:** 2026-12-16

## Added

- App overview: an "Estimated cost" section below Add-ons with the monthly AWS list price of the app's processes and the shared database, Redis and load balancer. Apps whose stack hasn't been upgraded yet get a callout that database and Redis costs are missing, with the upgrade command
- Storybook for developing components in isolation (`npm run storybook`, or `just storybook`)
- `justfile` with recipes for local development (`just dev` starts the dev server on port 8080)

## Fixed

- Add-ons show the database and Redis names for the newer settings shape
- `npm run stop` now stops the dev server on port 8080 instead of the unused port 5173

---

[← Back to Changelog](../index.md)
