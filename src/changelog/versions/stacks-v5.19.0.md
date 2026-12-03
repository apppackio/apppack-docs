---
title: "stacks - v5.19.0"
tags: [stacks]
---

# Version 5.19.0

**Released:** 2026-12-03

## Changed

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

[← Back to Changelog](../index.md)
