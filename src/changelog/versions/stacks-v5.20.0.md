---
title: "stacks - v5.20.0"
tags: [stacks]
---

# Version 5.20.0

**Released:** 2026-12-17

## Added

- **Run your apps on AWS Graviton.** Apps can now run on arm64 (Graviton) processors instead of x86. Builds run on Graviton too, so your image is built natively for the processor it runs on.

    To switch an app, run `apppack upgrade app <app>`, set the `Architecture` parameter on its CloudFormation stack to `arm64`, then start a new build. Pipelines have the same parameter, and their review apps follow it. Graviton requires Fargate, and your app's dependencies need to support arm64. For buildpack apps that means `heroku/builder:24`. For Dockerfile apps it means a base image published for arm64, which most official images are.

## Changed

- Faster app starts work on Graviton too.

---

[← Back to Changelog](../index.md)
