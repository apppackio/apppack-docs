---
title: "cli - v4.9.0"
tags: [cli]
---

# Version 4.9.0

**Released:** 2026-12-03

## Added

- `apppack modify cluster --tls-policy` sets the TLS security policy on your cluster's HTTPS load balancer. Use it to keep supporting older clients (for example `--tls-policy ELBSecurityPolicy-TLS13-1-2-2021-06`) or to require TLS 1.3 only. `--tls-policy ""` puts the cluster back on AppPack's recommended policy, which stays current as you run `apppack upgrade cluster`. Run `apppack upgrade cluster` once before using it.
- `apppack modify app` and `apppack modify cluster` accept `--check`, like `create` and `upgrade`. It creates a CloudFormation change set and prints a link to it, so you can review the changes before anything is applied.

## Changed

- AWS API calls made by the CLI now identify themselves in CloudTrail. Requests carry `app/apppack-cli#<version>` in their user agent, so AppPack activity in your account is distinguishable from any other Go SDK client.
- Upgraded GoReleaser.
- Dropped five unused dependencies.
- Upgraded the S3 transfer library used by `db dump` and `db load`.
- Upgraded the libraries behind the interactive prompts.

## Fixed

- `apppack upgrade --check` now previews the same changes the upgrade itself makes. The change set could show settings you never changed being reset to their defaults, or fail on settings the stack's current version doesn't have yet.
- `dash` no longer labels the utilization graphs `web utilization (%%)`. The stray second percent sign came from a format string that is handed straight to the renderer, so it was never consumed.
- Logging in works on machines that have no user cache directory yet. Saving the auth token failed with `mkdir .../io.apppack: no such file or directory` on slim containers and fresh CI users, because only the last segment of the path was being created.
- `ps resize` no longer warns "Service does not exist" when resizing `postdeploy` or `pr-predestroy`.
- `upgrade database` no longer fails when the database was upgraded outside AppPack, either by an RDS automatic minor version upgrade or by hand.

---

[← Back to Changelog](../index.md)
