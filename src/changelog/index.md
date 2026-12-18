---
title: "AppPack Changelog"
# Keeps the per-release change sections out of the right rail.
toc_flat: true
---

# AppPack Changelog

This page aggregates changelogs from all AppPack repositories, showing the most recent changes first.

## [stacks v5.20.0](versions/stacks-v5.20.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2026-12-17

### Added

- **Run your apps on AWS Graviton.** Apps can now run on arm64 (Graviton) processors instead of x86. Builds run on Graviton too, so your image is built natively for the processor it runs on.

    To switch an app, run `apppack upgrade app <app>`, set the `Architecture` parameter on its CloudFormation stack to `arm64`, then start a new build. Pipelines have the same parameter, and their review apps follow it. Graviton requires Fargate, and your app's dependencies need to support arm64. For buildpack apps that means `heroku/builder:24`. For Dockerfile apps it means a base image published for arm64, which most official images are.

### Changed

- Faster app starts work on Graviton too.

---

## [dashboard v1.8.1](versions/dashboard-v1.8.1.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-12-17

### Fixed

- Estimated cost in us-east-1: the load balancer was priced at about $4/month instead of about $16, and Redis, RDS storage and Multi-AZ database prices were missing
- Scaling events in the activity feed now have an icon

---

## [dashboard v1.8.0](versions/dashboard-v1.8.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-12-17

### Added

- Estimated cost: Aurora Serverless v2 instances are priced as a min–max range from the cluster's ACU limits (standard and I/O-Optimized rates), including clusters that mix provisioned and serverless instances

### Changed

- Estimated cost: the section is collapsed by default, with the monthly total (or range) on the header line. A short "excludes database and Redis" hint stays visible when those costs need a stack upgrade. The open/closed choice is remembered in the browser

---

## [ci-builder v2.10.1](versions/ci-builder-v2.10.1.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2026-12-16

### Fixed

- Fixed Graviton builds failing before they started.

---

## [dashboard v1.7.0](versions/dashboard-v1.7.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-12-16

### Added

- App overview: an "Estimated cost" section below Add-ons with the monthly AWS list price of the app's processes and the shared database, Redis and load balancer. Apps whose stack hasn't been upgraded yet get a callout that database and Redis costs are missing, with the upgrade command

### Fixed

- Add-ons show the database and Redis names for the newer settings shape

---

## [ci-builder v2.10.0](versions/ci-builder-v2.10.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2026-12-15

### Added

- **Graviton builds.** Builds now run on arm64 (Graviton) as well as x86, so apps that run on Graviton are built natively for it.
- If a buildpack app on Graviton uses a builder without arm64 support, such as `heroku/builder:22`, the build stops right away and tells you to switch to `heroku/builder:24`.

---

## [stacks v5.19.1](versions/stacks-v5.19.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2026-12-14

### Fixed

- **Review app pre-destroy commands now run.** Your `pre_destroy_command` runs
    before a review app is removed, including when its pull request closes.
    Requires the latest CLI, `apppack upgrade pipeline <pipeline>`, and newly
    created review apps.

---

## [cli v4.10.1](versions/cli-v4.10.1.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-12-10

### Fixed

- **Review app pre-destroy commands now run.** Your `pre_destroy_command` runs before a review app is removed, including when its pull request closes. Requires `apppack upgrade pipeline <pipeline>`.

---

## [control-plane v5.0.0](versions/control-plane-v5.0.0.md)

[control-plane](tags.md#tag:control-plane){ .md-tag .md-tag-icon .md-tag--control-plane }

**Release date:** 2026-12-10

### Fixed

- Deploying an autoscaled app no longer reduces its process count to the minimum.
- Fixed GitHub deployment status updates failing for some apps.
- Review app `pre_destroy_command` settings are now recognized and kept in sync
    with your latest code and config.
- Review apps can start without an `apppack.toml` or `app.json` file.
- Fixed deployment failures with newer app templates.

---

## [dashboard v1.6.2](versions/dashboard-v1.6.2.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-12-10

### Changed

- Builds page: the deploy confirmation names the branch it builds from

---

## [cli v4.10.0](versions/cli-v4.10.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-12-08

### Added

- `db dump --no-download` leaves the dump in S3 and prints its location instead of downloading it. Add `--json` to get the location as JSON.
- `db dumps` command to list the database dumps stored for an app.
- `db load --from-app <app>` replaces this app's database with a copy of another app's, in one step and without downloading it to your machine. Use `--from-app <app>:<dump>` to load an existing dump from `db dumps`. Postgres only.

### Changed

- Upgraded the AWS SDK.
- Upgraded the library behind the interactive prompts.

### Fixed

- `db dump` exits with an error status when the dump fails. It used to print the error and exit successfully.
- `db load` exits with an error status when the load fails. It used to exit successfully.

---

## [dashboard v1.6.1](versions/dashboard-v1.6.1.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-12-07

### Fixed

- Users with an unverified email no longer get stuck in a login redirect loop; they see the verify-email page again

---

## [cli v4.9.0](versions/cli-v4.9.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-12-03

### Added

- `apppack modify cluster --tls-policy` sets the TLS security policy on your cluster's HTTPS load balancer. Use it to keep supporting older clients (for example `--tls-policy ELBSecurityPolicy-TLS13-1-2-2021-06`) or to require TLS 1.3 only. `--tls-policy ""` puts the cluster back on AppPack's recommended policy, which stays current as you run `apppack upgrade cluster`. Run `apppack upgrade cluster` once before using it.
- `apppack modify app` and `apppack modify cluster` accept `--check`, like `create` and `upgrade`. It creates a CloudFormation change set and prints a link to it, so you can review the changes before anything is applied.

### Changed

- AWS API calls made by the CLI now identify themselves in CloudTrail. Requests carry `app/apppack-cli#<version>` in their user agent, so AppPack activity in your account is distinguishable from any other Go SDK client.
- Upgraded GoReleaser.
- Dropped five unused dependencies.
- Upgraded the S3 transfer library used by `db dump` and `db load`.
- Upgraded the libraries behind the interactive prompts.

### Fixed

- `apppack upgrade --check` now previews the same changes the upgrade itself makes. The change set could show settings you never changed being reset to their defaults, or fail on settings the stack's current version doesn't have yet.
- `dash` no longer labels the utilization graphs `web utilization (%%)`. The stray second percent sign came from a format string that is handed straight to the renderer, so it was never consumed.
- Logging in works on machines that have no user cache directory yet. Saving the auth token failed with `mkdir .../io.apppack: no such file or directory` on slim containers and fresh CI users, because only the last segment of the path was being created.
- `ps resize` no longer warns "Service does not exist" when resizing `postdeploy` or `pr-predestroy`.
- `upgrade database` no longer fails when the database was upgraded outside AppPack, either by an RDS automatic minor version upgrade or by hand.

---

## [stacks v5.19.0](versions/stacks-v5.19.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2026-12-03

### Changed

- **Stronger HTTPS encryption by default.** Your apps' load balancer now uses
    AWS's newest TLS security policy, which only accepts TLS 1.3 and modern
    TLS 1.2 ciphers and adds post-quantum key exchange, protecting today's
    traffic against future decryption. It takes effect when you run
    `apppack upgrade cluster`. Current browsers and HTTP clients are unaffected,
    but very old clients that only support legacy TLS 1.2 ciphers will no longer
    be able to connect.
- **Configurable TLS policy.** By default, your cluster follows AppPack's
    recommended TLS policy and picks up future security improvements when you
    upgrade. If you need to support older clients, or want a stricter TLS
    1.3-only policy, set the `TlsPolicy` parameter on your cluster's
    CloudFormation stack. A policy you set yourself is kept across upgrades.

---

## [stacks v5.18.1](versions/stacks-v5.18.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2026-11-25

### Changed

- **Larger database dumps and restores.** The task behind `apppack db dump` and
    `apppack db load` now has 120 GiB of temporary disk space, up from the 20 GiB
    default, so larger databases can be exported and imported.
- **Updated Python runtime.** The helper functions AppPack runs inside your
    stacks now use Python 3.13. No action is needed.

### Fixed

- Fixed stack updates that could delete or tear down resources that were still
    in use. In rare cases, changing certain settings could remove the GitHub OIDC
    provider (breaking GitHub Actions access) or run app teardown steps against a
    live app. Supporting resources now keep a stable identity across updates.
- Database log groups created by new database stacks now keep logs for 30 days
    as intended, instead of never expiring. Existing log groups are not changed.

---

## [dashboard v1.6.0](versions/dashboard-v1.6.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-11-25

### Added

- Builds page: a button to build and deploy the latest commit

### Changed

- Home and the app switcher show account names instead of account IDs
- Activity feed shows one expandable entry per deploy and collapses repeated events

### Fixed

- App switcher showed pipeline account headings in the wrong places
- Activity feed put new events at the bottom after a refresh
- Builds list shows branch names instead of `refs/heads/...`

---

## [ci-builder v2.9.0](versions/ci-builder-v2.9.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2026-11-24

### Added

- Config vars listed under `[build] secrets` in `apppack.toml` are passed to
    Dockerfile builds as BuildKit secrets instead of build args, keeping them out
    of the image history and provenance attestations:

    ```toml
    [build]
    system = "dockerfile"
    secrets = ["NPM_TOKEN"]
    ```

    Read them in the Dockerfile with
    `RUN --mount=type=secret,id=NPM_TOKEN,env=NPM_TOKEN`. Buildpack builds reject
    `secrets`.

### Changed

- Updated the `pack` CLI to 0.40.11

### Fixed

- Buildpack builds no longer download the builder and stack images twice.
- A `[build] builder` hosted outside Docker Hub now works, such as one on
    `gcr.io`, `ghcr.io` or `public.ecr.aws`.

---

## [ci-builder v2.8.0](versions/ci-builder-v2.8.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2026-11-13

### Added

- After pushing the commit, `build-NNN` and `latest` tags, the builder invokes
    the app's SOCI index generator asynchronously when
    `SOCI_GENERATOR_FUNCTION_ARN` is set. It sends only the tag to convert; the
    generator reads the repository and registry from its environment. An empty
    variable is a no-op, so existing stacks are unchanged.

### Changed

- Updated the `pack` CLI to 0.40.10

### Fixed

- The deploy job constructs the GHCR image reference from the run id. It
    previously read an empty `build-image` job output and could not publish.

---

## [stacks v5.18.0](versions/stacks-v5.18.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2026-11-13

### Added

- **Faster app starts.** New builds are automatically optimized so your app can
    begin serving traffic before the whole container image has finished
    downloading. No app or configuration changes are needed. The improvement is
    most noticeable with larger images and on new deployments or rollbacks.

---

## [dashboard v1.5.0](versions/dashboard-v1.5.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-10-12

### Added

- Build status bar on app pages: live phase progress, elapsed time and a switcher for concurrent builds (#16)

### Fixed

- Build page elapsed time showed NaN; it now ticks while running
- Build page shows branch names instead of `refs/heads/...`

---

## [dashboard v1.4.0](versions/dashboard-v1.4.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-10-05

### Added

- Logs page: live tail and past time ranges, filtered by build, service, task and level
- Activity feed "View logs" and Overview service cards open the Logs page

---

## [cli v4.8.4](versions/cli-v4.8.4.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-09-24

### Changed

- Upgraded the AWS SDK.

---

## [cli v4.8.3](versions/cli-v4.8.3.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-09-22

### Fixed

- Interactive prompts no longer hide the options listed above the default. Any select whose default wasn't the first option rendered only from the default down, so `create app`'s "Public S3 Bucket" prompt defaulting to `no` showed no `yes` at all, and the instance-class pickers hid every class above the default. Pressing an arrow key revealed the missing options. Affects the yes/no addon prompts (private/public S3, SQS, database, Redis, Aurora, multi-AZ), the database and Redis instance-class pickers, and the database/Redis instance selectors.
- `config list -j` works again. `-j` was a shorthand for `--json` on `config list` before 4.7.0 promoted `--json` to a global flag, and removing the global shorthand in 4.8.2 took `config list -j` with it. The shorthand is registered on `config list` again; `--json` continues to work everywhere.
- The CLI now exits non-zero when it panics. A recovered panic was reported to Sentry and printed a message, but the process still exited 0, so CI jobs and scripts treated a crashed command as a success. The panic message now goes to stderr.

---

## [dashboard v1.3.0](versions/dashboard-v1.3.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-08-19

### Added

- Activity feed links scheduler task failures to their ECS task and logs (#173)

### Fixed

- Long activity reason/command text truncates with an ellipsis and tooltip

---

## [cli v4.8.2](versions/cli-v4.8.2.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-08-10

### Fixed

- `db load` no longer fails with a shorthand collision error. Its `--jobs`/`-j` flag was clashing with the global `--json`/`-j` flag added in 4.7.0, breaking every `db load` invocation. `--json` no longer has a shorthand; `db load -j <n>` is unchanged.

---

## [cli v4.8.1](versions/cli-v4.8.1.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-08-07

### Fixed

- `create database` now honors flags like `--engine` instead of re-prompting for them. Any flag you set explicitly (`--engine`, `--instance-class`, `--multi-az`, etc.) is used directly and its interactive prompt is skipped. `--engine` accepts the fully-qualified engine name (`mysql`, `postgres`, `aurora-mysql`, `aurora-postgresql`) and is validated so a typo fails fast.
- `create app`/`create pipeline` now respect the `--addon-database` and `--addon-redis` flags, which were previously accepted but ignored. Interactively they preselect the addon; non-interactively they auto-select when the cluster has a single database/redis instance, and otherwise list the choices (use `--addon-database-name`/`--addon-redis-name` to pick one).

---

## [cli v4.8.0](versions/cli-v4.8.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-07-24

### Added

- `ps restart` command to restart your app's processes. By default it does a graceful, zero-downtime rolling restart (spins up replacement containers before stopping the old ones); add `--force` to immediately stop the running containers and let them relaunch.
- `version check` command to check if a newer CLI version is available.
- `version update` command to download and install the latest CLI version from GitHub releases.
- `shell --live`/`ps exec --live` now show each process's size (CPU/memory) in the selector, and print an advisory naming the process and its size after connecting.

### Fixed

- `ps resize` no longer fails on apps that have never had a successful release.
- `shell` now only uses a login shell (`bash -l`) for buildpack apps, avoiding cases where it clobbered a `PATH` set by a Dockerfile-based app's image.
- `selfupdate` now errors clearly when a downloaded binary exceeds the size limit, instead of silently truncating it to a confusing checksum mismatch.
- Commands other than `auth` no longer fail with a raw SDK error when the local `~/.aws` config has a partial/incomplete `default` profile.

---

## [ci-builder v2.7.0](versions/ci-builder-v2.7.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2026-07-23

### Added

- CodeBuild environment variables are now mapped to neutral, industry-standard CI
    variable names and made available to builds — as `--build-arg` values for Docker
    builds and as environment variables for buildpack builds:
    * `CI_COMMIT_REF` — source ref (from `CODEBUILD_WEBHOOK_HEAD_REF`, falling back to
        `CODEBUILD_SOURCE_VERSION` for manual builds)
    * `CI_COMMIT_SHA` — resolved commit SHA (from `CODEBUILD_RESOLVED_SOURCE_VERSION`)
    * `CI_BUILD_STARTED_AT` — build start time (from `CODEBUILD_START_TIME`)
    * `CI_REPOSITORY_URL` — repository clone URL (from `CODEBUILD_SOURCE_REPO_URL`)

    Each variable is only set when its source value is present, so Dockerfile `ARG`
    defaults are preserved on non-CodeBuild or manual runs.

---

## [ci-builder v2.6.0](versions/ci-builder-v2.6.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2026-07-21

### Changed

- Removed support for EOL `heroku-20` builds

### Fixed

- Builds that use an in-dyno test database or Redis add-on (`heroku-postgresql:in-dyno`,
    `heroku-redis:in-dyno`) could intermittently fail during the pre-build phase with an
    error like `The container name "/db" is already in use`. These add-on containers now
    start with unique names, so a build no longer collides with a leftover container from
    a previous run.

---

## [cli v4.7.0](versions/cli-v4.7.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2026-06-24

### Added

- `--json` persistent flag for machine-readable CLI output.
- `modify app` command to update some parameters of application/pipeline stacks.
- `build start` command now accepts optional `--ref` flag to build from specific git references (branches, tags, or commit hashes).

### Changed

- `create app`/`create pipeline` now guide repository authentication through AWS Code Connections (GitHub App) instead of the deprecated CodeBuild OAuth flow.
- Migrated interactive prompts from survey to huh.
- Upgraded to AWS SDK for Go v2.
- Updated to Go 1.25.4, upgraded go-jose to v4, and refreshed dependencies.

### Fixed

- Fixed issue where a stack update could revert unexpected parameters to template defaults.
- `ps resize` no longer prints a misleading warning for release/scheduler processes.
- Fixed `destroy` retry exit code.
- Handle `LoadBalancerNotFound` during cluster deletion.
- Added DynamoDB attribute tags so the SDK v2 correctly unmarshals stack items.

---

## [dashboard v1.2.0](versions/dashboard-v1.2.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-03-06

### Added

- Renovate configuration and workflow for automated dependency updates (pinning tailwindcss to v3, vue-router to v4)
- Pre-commit hooks: JSON/YAML validation, GitHub workflow and Renovate config schema checks, eslint, prettier
- Smoke tests with Vitest to catch dependency breakage

### Changed

- Updated dependencies to latest compatible versions

### Removed

- Storybook and related dependencies
- Unused dependencies

### Fixed

- Chart.js v4 compatibility for metrics charts
- Vega charts not rendering in production (blank white screen)

---

## [dashboard v1.1.0](versions/dashboard-v1.1.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-01-14

### Added

- Multi-container CPU/Memory metrics support in beta metrics page with process type checkboxes (web, worker, etc.)
- CPU/Memory charts now show both average and maximum values for better insight into typical usage vs peaks
- Extended timeframe options: 1 month, 3 months, 6 months, and 1 year (with appropriate data resolution)

### Fixed

- Chart line layering: average values now render on top of max values, and response time percentiles render in correct order (p99 on top) for better visibility

---

## [dashboard v1.0.0](versions/dashboard-v1.0.0.md)

[dashboard](tags.md#tag:dashboard){ .md-tag .md-tag-icon .md-tag--dashboard }

**Release date:** 2026-01-12

### Added

- Beta metrics page with interactive Vega-Lite charts featuring CPU/Memory usage, Response Time percentiles, Status Codes distribution, and Health & Errors visualization with deployment markers, clickable legends, and click-to-pin data point comparison

---

## [stacks v5.17.3](versions/stacks-v5.17.3.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-11-04

### Fixed

- Fixed errors during application tear down process

---

## [stacks v5.17.2](versions/stacks-v5.17.2.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-11-04

### Fixed

- Fixed errors during application tear down process

---

## [stacks v5.17.1](versions/stacks-v5.17.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-11-04

### Fixed

- Fixed errors during new account creation process

---

## [ci-builder v2.5.0](versions/ci-builder-v2.5.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2025-10-21

### Added

- Tear down review apps when a PULL_REQUEST_CLOSED event is received.

---

## [stacks v5.17.0](versions/stacks-v5.17.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-10-21

### Added

- Automatically tear down review apps when a PR is closed. Previously, review apps were only removed when a PR was merged.

---

## [ci-builder v2.4.0](versions/ci-builder-v2.4.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2025-09-22

### Fixed

- Enable Codebuild to archive `apppack.toml` from non-standard locations

### Security

- Updated Go version and underlying dependencies

---

## [stacks v5.16.0](versions/stacks-v5.16.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-09-22

### Added

- Clear app build cache directory every 60 days through a Cloudwatch event.

### Changed

- Consolidate duplicate empty_s3_bucket lambda implementations into single enhanced version

---

## [stacks v5.15.1](versions/stacks-v5.15.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-09-22

### Fixed

- Avoid trying to replace existing load balancers when updating the stack.

---

## [ci-builder v2.3.0](versions/ci-builder-v2.3.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2025-09-19

### Added

- apppack.toml file is now accessible by APPPACK_TOML environment variable, allowing different services in different environments.

---

## [stacks v5.15.0](versions/stacks-v5.15.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-09-16

### Changed

- Extend Athena query date range for load balancer logs from 60 days to full history (starting 2022/01/01)

### Fixed

- Update load balancer logs Athena query to include new `conn_trace_id` field
- Ensure all IAM policy statements include a proper `Sid` field
- Remove redundant port specifications in SecurityGroupEgress rules

---

## [cli v4.6.7](versions/cli-v4.6.7.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2025-08-14

### Fixed

- Fix for a change in heroku/builder:24 causing HOME=/root resulting in various permissions errors.

---

## [ci-builder v2.2.0](versions/ci-builder-v2.2.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2025-06-16

### Changed

- Updated embedded version of `pack` for all but `heroku/buildpacks:20` builders

### Fixed

- `heroku/builder:24` can now be used as a builder

---

## [cli v4.6.6](versions/cli-v4.6.6.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2025-03-31

### Fixed

- Handle and return a clear error for empty CloudFormation change sets instead of `ResourceNotReady` error.
- Raise an exception when no scheduled tasks are available for deletion.

---

## [cli v4.6.5](versions/cli-v4.6.5.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2025-03-06

### Fixed

- Properly ignore errors on region deletion if the legacy `dockerhub-access-token` is not found.

---

## [cli v4.6.4](versions/cli-v4.6.4.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2025-03-05

### Removed

- Region creation no longer requires Docker Hub credentials. Existing apps must be upgraded for compatibility.

### Fixed

- Resizing a non-existent service in an undeployed app no longer causes an error.
- Network issues are now displayed separately from authentication errors. Previously, network failures during authentication token refresh were incorrectly shown as authentication errors.

---

## [stacks v5.14.0](versions/stacks-v5.14.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2025-02-11

---

## [ci-builder v2.1.0](versions/ci-builder-v2.1.0.md)

[ci-builder](tags.md#tag:ci-builder){ .md-tag .md-tag-icon .md-tag--ci-builder }

**Release date:** 2025-02-10

### Fixed

- Release tasks work with latest metadata from Heroku Buildpacks

---

## [cli v4.6.3](versions/cli-v4.6.3.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2024-11-04

### Fixed

- Excluded `limitless` suffix from Aurora PostgreSQL version selection to ensure compatibility with general-purpose instance types.
- Verify existence of review app before resizing process with `ps resize`.

---

## [stacks v5.13.0](versions/stacks-v5.13.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2024-10-14

### Added

- Add `MultiAZEnabled` attribute to Redis cluster.

### Fixed

- Use `NumCacheClusters` for non-clustered Elasticache instance instead of `NumNodeGroups` & `ReplicasPerNodeGroup`

---

## [stacks v5.12.0](versions/stacks-v5.12.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2024-09-04

### Fixed

- Give Codebuild role access to repo tokens stored in codeconnections.

---

## [cli v4.6.2](versions/cli-v4.6.2.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2024-09-03

### Fixed

- Allow `apppack build` commands to work for non-pipeline apps.

---

## [stacks v5.11.0](versions/stacks-v5.11.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2024-09-03

### Changed

- Increase timeout limit from 90 sec to 360 sec on DB manager lambda to allow for retries.

### Fixed

- Catch all Postgres errors for retrying DB Manger lambda operations.
- Ensure `IamAuthCustomResource` deletes prior to deletion of `Egress` in the security groups.

---

## [cli v4.6.1](versions/cli-v4.6.1.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2024-08-28

### Fixed

- Revert the ability to provide `APPPACK_ACCOUNT` for multiple accounts.

---

## [cli v4.6.0](versions/cli-v4.6.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2024-08-28

### Changed

- Limits the number of custom domains to 4.
- `ps resize` raises a warning for non-existent service.
- `reviewapps` cmd optionally accepts `-c`/ `account` flag.
- Implemented a check that throws an error if neither the `-c` flag nor the `APPPACK_ACCOUNT` environment variable is set and the user has multiple accounts. This ensures that users specify an account explicitly to avoid ambiguity.

### Fixed

- Prevent `Ctrl+C` from exiting the remote shell session prematurely.

---

## [stacks v5.10.0](versions/stacks-v5.10.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2024-08-27

### Added

- Update legacy buckets to use new default ownership policy "bucket owner enforced"
- Allow Codebuild to fetch Codestar connections stored in Secrets Manager

---

## [cli v4.5.0](versions/cli-v4.5.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2024-05-16

### Changed

- Integrates AWS Session manager directly.
- Updated dependencies.
- Improve error handling for user info API call.
- Improve error message when user needs admin access.

---

## [stacks v5.9.0](versions/stacks-v5.9.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2024-04-26

### Added

- Added support for Redis 7.1 and made it default for all new clusters
- Additional outputs on stackApp: `TargetGroupArnSuffix`

### Changed

- Docker Hub credentials are no longer used or required when creating a region.
- Delete extraneous lambda for db resource ID in favor of native debresourceid.

### Fixed

- Allow Multi-AZ parameter to be toggled after Redis cluster creation.

---

## [stacks v5.8.0](versions/stacks-v5.8.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2024-04-24

### Changed

- Update database manager Lambda to use Python 3.11

---

## [stacks v5.7.3](versions/stacks-v5.7.3.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2024-02-15

### Added

- Additional outputs on stacks:
    * App: `TaskRoleArn`, `TargetGroupArn`, and `TargetGroupSuffix`
    * Database: `SecurityGroupId`

### Changed

- Removed ACL definition from utility buckets. ACLs are deprecated in favor of bucket policies.

---

## [stacks v5.7.2](versions/stacks-v5.7.2.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-10-13

### Changed

- Remove restrictions on iam:GetRole for review apps to workaround Cloudformation issues

---

## [stacks v5.7.1](versions/stacks-v5.7.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-10-13

### Fixed

- Removed tag condition from IAM role statement and ELBv2 target groups. Tags aren't applied atomically, so you can end up with resources that can't be udpated or destroyed because they didn't have a tag applied yet.

---

## [stacks v5.7.0](versions/stacks-v5.7.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-10-11

### Changed

- Updated Lambdas from Python 3.7 to 3.11
- Increased timeout on database manager Lambdas to 90 seconds

---

## [stacks v5.6.0](versions/stacks-v5.6.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-09-12

### Fixed

- Prevent review app deletion from removing all files from S3 bucket

---

## [stacks v5.5.2](versions/stacks-v5.5.2.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-09-08

### Fixed

- Added additional IAM permission to handle undocumented AWS change

---

## [stacks v5.5.1](versions/stacks-v5.5.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-08-30

### Changed

- Database Resource IDs now use native Cloudformation attributes instead of a custom resources

### Fixed

- Logic error around the creation of SQS config variable

---

## [stacks v5.5.0](versions/stacks-v5.5.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-07-21

### Changed

- No longer explicitly creates ECS Service Linked Role. AWS now creates this role automatically.

---

## [stacks v5.4.0](versions/stacks-v5.4.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-05-03

### Changed

- S3 buckets now set Ownership Controls to handle new AWS defaults

---

## [stacks v5.3.0](versions/stacks-v5.3.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-04-24

### Changed

- Surface load balancer security group in cluster stack output

---

## [stacks v5.2.3](versions/stacks-v5.2.3.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-04-24

### Fixed

- Updated instance type filter for RDS Performance Insights based on current instance classes

---

## [stacks v5.2.2](versions/stacks-v5.2.2.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-04-21

### Fixed

- Scope ECS event delivery to the specific cluster

---

## [stacks v5.2.1](versions/stacks-v5.2.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-04-07

### Fixed

- Make sure the ECS ServiceLinkedRole description matches the one created by AWS.

---

## [stacks v5.2.0](versions/stacks-v5.2.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-04-07

### Changed

- Moved ECS ServiceLinkedRole creation from the cluster stack to the account stack. AWS made changes that prevent the role from being in multiple stacks.

---

## [cli v4.3.0](versions/cli-v4.3.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2023-03-27

### Added

- CLI automatically checks for updates
- Report crashes to Sentry

### Changed

- `shell` command no longer requires `wc` in the remote container

### Fixed

- `upgrade region` now works as expected
- `create database` only shows valid instance sizes

---

## [stacks v5.1.0](versions/stacks-v5.1.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-03-27

### Changed

- Use latest load balancer TLS Policy
- Updated Codebuild IAM Policy to allow it be used by external builds to start the Codebuild build

---

## [cli v4.4.0](versions/cli-v4.4.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2023-03-25

### Changed

- Upgraded to Go 1.22 and updated dependencies

### Fixed

- Allow `ps` to work on clusters with large active task counts

---

## [stacks v5.0.0](versions/stacks-v5.0.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-03-21

### Added

- Added an Athena Workgroup to the cluster stack which defines the results location and encryption configuration
- Update policies for changes at AWS
    * Updated Cloudwatch log access policy with newly added permissions
    * Explicity set the public access configuration on Public S3 buckets
    * Explicity allow `ecs:TagResource` for AppPack and app users
    * Added role for all cross-account event rules

### Changed

- Switched the build scripts from being delivered via the stack to being delivered via the build container
- Pipeline ECR repositories will now retain 200 images (instead of 50)

---

## [cli v4.2.0](versions/cli-v4.2.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2023-03-03

### Added

- `shell` command now supports Dockerfile builds
- `ps resize` can now be run on a pipeline to apply to all review apps
- `create custom-domain` now supports wildcard domains
- `create redis` now lists available instance sizes

### Fixed

- `upgrade pipeline` works with latest changes to stack

---

## [stacks v4.4.0](versions/stacks-v4.4.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-03-03

### Added

- Support wildcard custom domains

---

## [stacks v4.3.0](versions/stacks-v4.3.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-01-30

### Added

- Added `SQSQueue` to app stack output

### Changed

- Allow `keys` and `info` commands for Redis users

---

## [cli v4.1.0](versions/cli-v4.1.0.md)

[cli](tags.md#tag:cli){ .md-tag .md-tag-icon .md-tag--cli }

**Release date:** 2023-01-10

### Added

- Experimental `dash` command for viewing app metric graphs

### Changed

- Upgraded to Go 1.19 and updated dependencies

### Fixed

- Prevent using an invalid index when deleting scheduled tasks which led to panic

---

## [stacks v4.2.1](versions/stacks-v4.2.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-01-09

### Fixed

- Prefetch pack images from mirror to avoid check during build

---

## [stacks v4.2.0](versions/stacks-v4.2.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2023-01-09

### Added

- Requests to Docker Hub will now be proxied through AppPack's mirror to avoid rate limiting.
- Option to use embedded builder in app stack

---

## [stacks v4.1.3](versions/stacks-v4.1.3.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2022-11-18

---

## [stacks v4.1.2](versions/stacks-v4.1.2.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2022-11-01

### Fixed

- Permissions on review app public S3 buckets had a double `/` in the path, which  caused the prefix to be inaccessible without a double  `/`.

---

## [stacks v4.1.1](versions/stacks-v4.1.1.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2022-10-27

### Fixed

- Show proper version in the stack output

---

## [stacks v4.1.0](versions/stacks-v4.1.0.md)

[stacks](tags.md#tag:stacks){ .md-tag .md-tag-icon .md-tag--stacks }

**Release date:** 2022-10-27

### Added

- #### Account
- Added `glue:*` and `athena:*` permissions to the `admin` role.
- #### Cluster
- Glue database and table for querying load balancer logs

---

