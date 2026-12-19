# Security Policy

## Reporting a Vulnerability

Please report security issues privately to **security@spork.run**. Do not open public GitHub issues for suspected security vulnerabilities.

We aim to acknowledge reports within 48 hours and provide a remediation timeline shortly after reproducing the issue.

## Supported Versions

Security fixes are released on the latest minor version of each official Spork SDK (`@spork-run/sdk`, `@spork-run/cli`, `spork-python`, `spork-go`, `spork-php`, `spork-ruby`, `spork-rust`).

## Supply-Chain & Design Guarantees

Every official Spork SDK and CLI is built to be straightforward to audit:

- **Minimal dependencies:** `@spork-run/sdk`, `spork-python`, `spork-go`, `spork-php`, and `spork-ruby` ship with **zero runtime dependencies**. `@spork-run/cli` depends only on `@spork-run/sdk`. `spork-rust` uses `#![forbid(unsafe_code)]` and standard Rust ecosystem crates (`reqwest` with `rustls-ring`, `serde`, `tokio`, `hmac`, `sha2`, `uuid`, `bytes`).
- **Readable, unminified artifacts:** No obfuscation, no bundled blobs, no `preinstall`/`postinstall` lifecycle scripts, and no telemetry or background phone-home calls.
- **Safe HTTP defaults:** All clients refuse automatic `3xx` redirects by default so `Authorization: Bearer` headers are never forwarded cross-origin, redact API keys from debug/repr output, sanitize multipart header names, and use constant-time **Standard Webhooks** (`webhook-id`, `webhook-timestamp`, `webhook-signature`) HMAC-SHA256 verification with replay-window checks.
- **Verified provenance:** Official registry releases are published from public GitHub Actions workflows using OIDC Trusted Publishing (`--provenance` on npm, Trusted Publishers on PyPI, RubyGems, and crates.io).
