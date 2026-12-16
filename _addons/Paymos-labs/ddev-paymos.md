---
title: "Paymos-labs/ddev-paymos"
github_url: "https://github.com/Paymos-labs/ddev-paymos"
description: "Official zero-dependency DDEV add-on for Paymos crypto payments (Merchant API v1 CLI and local webhook verifier)"
user: "Paymos-labs"
repo: "ddev-paymos"
repo_id: 1497698789
default_branch: "main"
tag_name: "v1.0.0"
ddev_version_constraint: ">= v1.24.0"
dependencies: []
type: "contrib"
created_at: "2026-12-15"
updated_at: "2026-12-15"
workflow_status: "unknown"
stars: 0
---

# Paymos Crypto Payments for DDEV (`ddev-paymos`)

[![CI](https://github.com/Paymos-labs/ddev-paymos/actions/workflows/ci.yml/badge.svg)](https://github.com/Paymos-labs/ddev-paymos/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Official zero-dependency DDEV add-on for [Paymos](https://paymos.io), a custodial crypto payment processor for merchants and web developers. Test invoices, inspect balances, sign canonical `X-Webhook-Signature` headers, and deliver synthetic webhooks to your local WordPress, Drupal, Craft CMS, TYPO3, Concrete CMS, Magento, or Laravel endpoints directly inside your DDEV `web` container.

## Features

- **Zero third-party runtime dependencies:** Pure Python 3.9+ standard library (`paymos/paymos_cli.py`) invoked via `python3 -IB` inside DDEV's `web` container — no PHP extensions, Composer packages, or extra Docker containers required.
- **Single canonical API host:** Connects exclusively to `https://api.paymos.io` for both Production (`pk_live_*` / `rk_live_*`) and Sandbox (`pk_test_*` / `rk_test_*`).
- **Canonical HMAC-SHA256 request signing:** Implements `Authorization: HMAC-SHA256 {api_key}:{base64_hmac_sha256}` and `X-Request-Timestamp` with empty-string body hashing on bodyless requests and RFC 3986 sorted query canonicalization.
- **Local webhook signing, verification & delivery:** Sign, verify (constant-time `hmac.compare_digest` with dual-`v1=` header rotation, dual-secret rotation, and 300s replay protection), and `POST` synthetic Paymos webhooks strictly to local loopback or `*.ddev.site` targets (`127.0.0.1`, `localhost`, `[::1]`, `*.ddev.site`) with a fail-closed SSRF guard.
- **Currency & precision guardrails:** Validates all 5 settlement assets — 4 stablecoins (`USDT`, `USDC`, `USD1`, `DAI`, 2 decimals) and gold-backed `XAUT` (6 decimals) — plus all 45 ISO 4217 fiat pricing currencies (exact 0/2/3 decimal precision) and hosted checkout URLs (`https://checkout.paymos.io/invoice/{id}`).

## Supported Assets, Networks & Pricing

- **Settlement assets:** 4 stablecoins (`USDT`, `USDC`, `USD1`, `DAI`) and gold-backed `XAUT` (see [Supported Currencies & Networks](https://paymos.io/docs/supported-currencies)).
- **Mainnet networks:** 13 deposit networks (`TRC20`, `ERC20`, `BEP20`, `POLYGON`, `ARBITRUM`, `OPTIMISM`, `BASE`, `TON`, `AVAX`, `SOL`, `NEAR`, `SUI`, `PLASMA`) and 11 withdrawal networks (`NEAR` and `SUI` are deposit-only).
- **Pricing:** Standard **1.0%** incoming processing fee (configurable 0–100% payer pass-through; reduced down to **0.3%** on request for high-volume merchants) and **0% Paymos withdrawal commission** (disclosed subsidised network fee only). See [Paymos Pricing](https://paymos.io/pricing).

## Installation

Requires DDEV `>= v1.24.0`:

```bash
ddev add-on get Paymos-labs/ddev-paymos
```

Verify installation:

```bash
ddev paymos version
ddev paymos time
```

To remove the add-on cleanly (all add-on files carry `#ddev-generated`):

```bash
ddev add-on remove paymos
```

## Configuration

Never commit real Paymos API secrets or webhook secrets to Git. Add `.ddev/.env.paymos` to your `.gitignore` and configure credentials using either `.ddev/.env.paymos` (loaded automatically by `ddev paymos` without restarting containers) or `.ddev/.env.web` (followed by `ddev restart`):

```dotenv
# .ddev/.env.paymos (do not commit!)
PAYMOS_API_KEY=pk_test_your_payment_key
PAYMOS_API_SECRET=sk_test_your_api_secret
PAYMOS_WEBHOOK_SECRET=whsec_your_webhook_secret
# Optional secondary secret during rotation:
# PAYMOS_WEBHOOK_SECRET_SECONDARY=whsec_your_previous_secret
# Optional default project ID for `ddev paymos invoice create`:
# PAYMOS_PROJECT_ID=prj_your_project_id
```

You can also use DDEV's built-in dotenv helper:

```bash
ddev dotenv set .ddev/.env.paymos \
  --paymos-api-key=pk_test_your_payment_key \
  --paymos-api-secret=sk_test_your_api_secret \
  --paymos-webhook-secret=whsec_your_webhook_secret
```

Process environment variables (from `.ddev/.env.web` or `web_environment`) always take precedence over `.ddev/.env.paymos`.

## Usage

### 1. Connectivity, Clock Skew & HMAC Auth Check

```bash
# Unauthenticated GET /v1/time connectivity & clock skew check
ddev paymos time --no-auth

# GET /v1/time + authenticated HMAC probe
# (runs GET /v1/invoices?limit=1 for pk_* Payment keys or GET /v1/balances for rk_* Payout keys)
ddev paymos time
```

### 2. Invoices

```bash
# Create an invoice (validates currency precision and hosted checkout URL)
ddev paymos invoice create \
  --project prj_123 \
  --amount 49.99 \
  --currency USD \
  --order order-1001

# List invoices with canonical RFC 3986 query filters
ddev paymos invoice list --project prj_123 --limit 10 --status paid --status paid_over

# Retrieve an invoice by ID
ddev paymos invoice get inv_74BPZFhr9qy9Uz2fbRkdJX

# Cancel an open invoice
ddev paymos invoice cancel inv_74BPZFhr9qy9Uz2fbRkdJX --reason "Customer requested cancellation"
```

### 3. Balances (Payout Key `rk_*`)

```bash
# Requires a Payout key (rk_live_* or rk_test_*)
ddev paymos balances
```

### 4. Local Webhook Signing, Verification & Delivery

Test your local WordPress, Drupal, Craft CMS, TYPO3, Concrete CMS, Magento, or Laravel webhook handler against canonical Paymos `X-Webhook-Signature` headers (`t={unix},v1={64-lower-hex}[,v1=...]`, signed over `{t}.{raw_utf8_body}`):

```bash
# Sign a raw payload file and output canonical X-Webhook-Signature JSON
ddev paymos webhook sign --payload @tests/fixtures/invoice-paid.json

# Print raw header value for piping directly into curl
SIG="$(ddev paymos webhook sign --raw --payload @event.json)"
curl -sS -X POST http://127.0.0.1/paymos/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: ${SIG}" \
  --data-binary @event.json

# Sign with dual-v1 rotation (primary + secondary secret env vars)
ddev paymos webhook sign \
  --payload @event.json \
  --secret-env PAYMOS_WEBHOOK_SECRET \
  --secondary-secret-env PAYMOS_WEBHOOK_SECRET_SECONDARY

# Verify a signature locally (constant-time, 300s default replay window)
ddev paymos webhook verify \
  --header "t=1700000000,v1=..." \
  --payload @event.json \
  --tolerance 300 \
  --require-known-event

# Sign and deliver directly to a local loopback or *.ddev.site endpoint
ddev paymos webhook send \
  --url http://127.0.0.1/paymos/webhook \
  --payload @event.json
```

> **SSRF protection:** `ddev paymos webhook send` strictly allowlists `127.0.0.1`, `localhost`, `[::1]`, and `*.ddev.site` targets and refuses HTTP `3xx` redirects fail-closed.

## Documentation & Resources

- [Paymos Overview & API Reference](https://paymos.io/docs/overview)
- [Webhook Verification Guide](https://paymos.io/docs/webhooks/verify)
- [Sandbox & Testing Guide](https://paymos.io/docs/testing)
- [Supported Currencies & Networks](https://paymos.io/docs/supported-currencies)
- [Server SDKs](https://paymos.io/docs/server-sdks)
- [Error Codes (RFC 9457)](https://paymos.io/docs/errors/codes)
- [Pricing](https://paymos.io/pricing)
- [Privacy Policy](https://paymos.io/privacy)

## Security & Support

- Report security issues privately to **security@paymos.io** (see [SECURITY.md](https://github.com/Paymos-labs/ddev-paymos/blob/main/SECURITY.md)).
- General support: **support@paymos.io**.
- Maintained by **Paymos Labs** (`Alex Volkov <alex@paymos.io>`).

## License

MIT License — see [LICENSE](https://github.com/Paymos-labs/ddev-paymos/blob/main/LICENSE).
