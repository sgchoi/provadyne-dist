# Provadyne — Downloads

Official release binaries for **[Provadyne](https://provadyne.com)** — local
**MISRA C:2023 · SEI CERT C · CWE** static analysis with AI-assisted fixes,
SARIF for GitHub code scanning, and ISO 26262-6 traceability. Runs 100% on your
machine; no cloud upload.

This repository hosts **binaries and releases only** — the source is private.

## Install (macOS)

```sh
curl -sSL https://provadyne.com/install.sh | sh
```

## Manual download

Grab the archive for your platform from the [latest release](https://github.com/sgchoi/provadyne-dist/releases/latest):

| Platform | Archive |
|---|---|
| macOS (Apple Silicon) | `provadyne-darwin-arm64-<tag>.tar.gz` |
| macOS (Intel) | `provadyne-darwin-amd64-<tag>.tar.gz` |
| Linux (x86-64) | `provadyne-linux-amd64-<tag>.tar.gz` |
| Windows (x86-64) | `provadyne-windows-amd64-<tag>.zip` |

Verify with `checksums.sha256`.

## CI (GitHub Action)

The engine ships on PyPI (`provadyne-engine`); the action installs it for you.
See the docs and quickstart at **[provadyne.com](https://provadyne.com)**.

## Links

- Website & docs: https://provadyne.com
- Pricing: https://provadyne.com/pricing
- Support: support@provadyne.com

Provadyne is a product of Smolgear. © 2026 Smolgear.
