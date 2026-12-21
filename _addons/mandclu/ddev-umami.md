---
title: "mandclu/ddev-umami"
github_url: "https://github.com/mandclu/ddev-umami"
description: "Installs Umami with dependencies"
user: "mandclu"
repo: "ddev-umami"
repo_id: 1504058809
default_branch: "main"
tag_name: "0.1.0"
ddev_version_constraint: ">= v1.23.0"
dependencies: []
type: "contrib"
created_at: "2026-12-20"
updated_at: "2026-12-20"
workflow_status: "success"
stars: 0
---

# ddev-umami

[![tests](https://github.com/mandclu/ddev-umami/actions/workflows/tests.yml/badge.svg)](https://github.com/mandclu/ddev-umami/actions/workflows/tests.yml)

A [DDEV](https://ddev.com/) add-on for self-hosted [Umami](https://umami.is/) (privacy-first, cookieless web analytics), bundled with a dedicated PostgreSQL database and ad-blocker-resistant endpoint defaults.

## Prerequisites

- DDEV `>= v1.23.0`

## Installation

```bash
ddev add-on get mandclu/ddev-umami
ddev restart
```

Or install from a local checkout:

```bash
ddev add-on get /path/to/ddev-umami
ddev restart
```

During installation, `.ddev/.env.umami` is initialized with a random `APP_SECRET` and ad-blocker-resistant defaults (`TRACKER_SCRIPT_NAME=insights.js` and `COLLECT_API_ENDPOINT=/telemetry/send`) if not already set.

## Usage

Open the Umami UI in your browser:

```bash
ddev umami
```

Default credentials on first boot are `admin` / `umami`—change the password immediately under **Settings → Profile**.

### URLs & Endpoints

| Endpoint | URL | Notes |
| --- | --- | --- |
| Umami UI (HTTPS) | `https://<project>.ddev.site:3002` | Browser UI & tracker script |
| Umami UI (HTTP) | `http://<project>.ddev.site:3003` | Redirects / HTTP access |
| Internal URL (`web` container) | `http://umami:3000` | Use from PHP/Node/Drupal inside `web` |
| Tracker script (default) | `https://<project>.ddev.site:3002/insights.js` | Controlled by `TRACKER_SCRIPT_NAME` |
| Collection API (default) | `http://umami:3000/telemetry/send` | Controlled by `COLLECT_API_ENDPOINT` |

> **Note:** Default ports `3002`/`3003` are chosen to avoid colliding with `ddev-growthbook` (`3000`/`3100`).

### PostgreSQL Database

The add-on includes an `umami-db` (`postgres:16-alpine`) service by default:

| Setting | Value |
| --- | --- |
| Host | `umami-db` |
| Port | `5432` |
| Database | `umami` |
| Username | `umami` |
| Password | `umami_dev_password` |

## Configuration & Customization

### Secrets & Endpoint Paths (`.ddev/.env.umami`)

`APP_SECRET`, `TRACKER_SCRIPT_NAME`, and `COLLECT_API_ENDPOINT` are initialized automatically in `.ddev/.env.umami` on install. Re-running `ddev add-on get` preserves existing values.

- **`TRACKER_SCRIPT_NAME`:** Include the `.js` extension (e.g., `insights.js`).
- **`COLLECT_API_ENDPOINT`:** Must start with `/` (e.g., `/telemetry/send`).

> **Note:** If you do not want local secrets committed to your repository, add `.ddev/.env.umami` to your project's root `.gitignore`.

### Overriding Images, Ports, or Credentials

You can override defaults by setting environment variables in `.ddev/.env` or `.ddev/.env.umami`:

| Variable | Default |
| --- | --- |
| `UMAMI_DOCKER_IMAGE` | `ghcr.io/umami-software/umami:postgresql-latest` |
| `UMAMI_POSTGRES_IMAGE` | `postgres:16-alpine` |
| `UMAMI_POSTGRES_DB` | `umami` |
| `UMAMI_POSTGRES_USER` | `umami` |
| `UMAMI_POSTGRES_PASSWORD` | `umami_dev_password` |
| `UMAMI_HTTPS_PORT` | `3002` |
| `UMAMI_HTTP_PORT` | `3003` |

## Removal

```bash
ddev add-on remove umami
ddev restart
```

`ddev add-on remove umami` removes `#ddev-generated` files and `.ddev/.env.umami`. The persistent Docker volume (`umami-postgres`) is preserved by default; to delete it as well:

```bash
docker volume rm ddev-<project>_umami-postgres
```

## Testing

Run the automated `bats` test suite locally (requires `ddev` and `bats`):

```bash
bats tests/test.bats --filter-tags '!release'
```
