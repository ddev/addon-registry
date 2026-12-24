---
title: "UniRate-API/ddev-unirate"
github_url: "https://github.com/UniRate-API/ddev-unirate"
description: "DDEV add-on: the UniRate CLI (exchange rates, currency conversion, VAT rates) in your web container"
user: "UniRate-API"
repo: "ddev-unirate"
repo_id: 1508254500
default_branch: "main"
tag_name: "v0.1.0"
ddev_version_constraint: ">= v1.24.0"
dependencies: []
type: "contrib"
created_at: "2026-12-23"
updated_at: "2026-12-23"
workflow_status: "unknown"
stars: 0
---

# ddev-unirate

A [DDEV](https://ddev.com) add-on that installs the
[UniRate CLI](https://github.com/UniRate-API/unirate-cli) in your project's
web container, so you can look up exchange rates, convert amounts and check
EU VAT rates while you develop shop, invoice or pricing code, and use the
same key from your app through `UNIRATE_API_KEY`.

Data comes from the [UniRate API](https://unirateapi.com). A free API key is
enough for current rates, conversion, the currency list and VAT rates.

## Install

```sh
ddev add-on get UniRate-API/ddev-unirate
ddev dotenv set .ddev/.env --unirate-api-key=YOUR_KEY
ddev restart
```

DDEV passes variables from `.ddev/.env` into the web container, so your PHP,
Node or Python code can read `UNIRATE_API_KEY` too. Keep `.ddev/.env` out of
version control.

## Use

```sh
ddev unirate convert 100 USD EUR
ddev unirate rate USD JPY
ddev unirate rates EUR --json
ddev unirate currencies
ddev unirate vat DE
```

## How it works

`web-build/Dockerfile.unirate` downloads the release tarball for the
container's architecture (amd64 or arm64) and checks it against a pinned
SHA-256 before installing `/usr/local/bin/unirate`. Nothing else is added to
the image. `commands/web/unirate` adds the `ddev unirate` command.

## Remove

```sh
ddev add-on remove unirate
```

## License

Apache-2.0. Made by [UniRate API](https://unirateapi.com).
