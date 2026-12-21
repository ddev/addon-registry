---
title: "mandclu/ddev-matomo"
github_url: "https://github.com/mandclu/ddev-matomo"
description: "Installs Matomo with dependencies"
user: "mandclu"
repo: "ddev-matomo"
repo_id: 1504681526
default_branch: "main"
tag_name: "0.1.0"
ddev_version_constraint: ">= v1.23.0"
dependencies: []
type: "contrib"
created_at: "2026-12-20"
updated_at: "2026-12-20"
workflow_status: "unknown"
stars: 0
---

# ddev-matomo

[![tests](https://github.com/mandclu/ddev-matomo/actions/workflows/tests.yml/badge.svg)](https://github.com/mandclu/ddev-matomo/actions/workflows/tests.yml)

A [DDEV](https://ddev.com/) add-on for self-hosted [Matomo](https://matomo.org/) On-Premise analytics, bundled with a dedicated MariaDB database.

## Prerequisites

- DDEV `>= v1.23.0`

## Installation

```bash
ddev add-on get mandclu/ddev-matomo
ddev restart
```

Or install from a local checkout:

```bash
ddev add-on get /path/to/ddev-matomo
ddev restart
```

During installation, random `MATOMO_DB_PASSWORD` and `MATOMO_DB_ROOT_PASSWORD` values are generated in `.ddev/.env.matomo` if not already set.

## Usage

Open the Matomo UI in your browser:

```bash
ddev matomo
```

### URLs & Endpoints

| Endpoint | URL | Notes |
| --- | --- | --- |
| Matomo UI (HTTPS) | `https://<project>.ddev.site:3004` | Browser UI & installer |
| Matomo UI (HTTP) | `http://<project>.ddev.site:3005` | HTTP access |
| Internal Tracking (`web` container) | `http://matomo/matomo.php` | Use from PHP/Drupal inside `web` |

### MariaDB Database

When completing the Matomo web installer on first launch, use:

| Setting | Value |
| --- | --- |
| Database Server | `matomo-db` |
| Database Name | `matomo` |
| Username | `matomo` |
| Password | Value of `MATOMO_DB_PASSWORD` in `.ddev/.env.matomo` |
| Table Prefix | `matomo_` |

## Configuration & Customization

### Credentials (`.ddev/.env.matomo`)

`MATOMO_DB_PASSWORD` and `MATOMO_DB_ROOT_PASSWORD` are generated automatically in `.ddev/.env.matomo` on install. Re-running `ddev add-on get` preserves existing values.

> **Note:** If you do not want local secrets committed to your repository, add `.ddev/.env.matomo` to your project's root `.gitignore`.

### Overriding Images, Ports, or Database Settings

You can override defaults in `.ddev/.env` or `.ddev/.env.matomo`:

| Variable | Default |
| --- | --- |
| `MATOMO_DOCKER_IMAGE` | `matomo:apache` |
| `MATOMO_DB_IMAGE` | `mariadb:11` |
| `MATOMO_HTTPS_PORT` | `3004` |
| `MATOMO_HTTP_PORT` | `3005` |
| `MATOMO_DB_NAME` | `matomo` |
| `MATOMO_DB_USER` | `matomo` |
| `MATOMO_DB_PREFIX` | `matomo_` |

## Removal

```bash
ddev add-on remove matomo
ddev restart
```

`ddev add-on remove matomo` removes `#ddev-generated` files and `.ddev/.env.matomo`. Persistent Docker volumes (`matomo-db`, `matomo-html`) are preserved by default; to delete them as well:

```bash
docker volume rm ddev-<project>_matomo-db ddev-<project>_matomo-html
```

## Testing

Run the automated `bats` test suite locally (requires `ddev` and `bats`):

```bash
bats tests/test.bats --filter-tags '!release'
```
