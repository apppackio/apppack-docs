---
title: "cli - v4.10.0"
tags: [cli]
---

# Version 4.10.0

**Released:** 2026-12-08

## Added

- `db dump --no-download` leaves the dump in S3 and prints its location instead of downloading it. Add `--json` to get the location as JSON.
- `db dumps` command to list the database dumps stored for an app.
- `db load --from-app <app>` replaces this app's database with a copy of another app's, in one step and without downloading it to your machine. Use `--from-app <app>:<dump>` to load an existing dump from `db dumps`. Postgres only.

## Changed

- Upgraded the AWS SDK.
- Upgraded the library behind the interactive prompts.

## Fixed

- `db dump` exits with an error status when the dump fails. It used to print the error and exit successfully.
- `db load` exits with an error status when the load fails. It used to exit successfully.

---

[← Back to Changelog](../index.md)
