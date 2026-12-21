---
title: "mandclu/ddev-growthbook"
github_url: "https://github.com/mandclu/ddev-growthbook"
description: "Installs GrowthBook with dependencies"
user: "mandclu"
repo: "ddev-growthbook"
repo_id: 1503738363
default_branch: "main"
tag_name: "0.1.0"
ddev_version_constraint: ">= v1.23.0"
dependencies: []
type: "contrib"
created_at: "2026-12-19"
updated_at: "2026-12-19"
workflow_status: "success"
stars: 0
---

# ddev-growthbook

[![tests](https://github.com/mandclu/ddev-growthbook/actions/workflows/tests.yml/badge.svg)](https://github.com/mandclu/ddev-growthbook/actions/workflows/tests.yml)

A [DDEV](https://ddev.com/) add-on for self-hosted [GrowthBook](https://www.growthbook.io/) (feature flagging & A/B experimentation platform), bundled with MongoDB and a PostgreSQL data warehouse.

## Prerequisites

- DDEV `>= v1.23.0`

## Installation

```bash
ddev add-on get mandclu/ddev-growthbook
ddev restart
```

Or install from a local checkout:

```bash
ddev add-on get /path/to/ddev-growthbook
ddev restart
```

During installation, random `JWT_SECRET` and `ENCRYPTION_KEY` values are generated in `.ddev/.env.growthbook` if not already set.

## Usage

Open the GrowthBook UI in your browser:

```bash
ddev growthbook
```

### URLs & Endpoints

| Endpoint | URL | Notes |
| --- | --- | --- |
| GrowthBook UI (HTTPS) | `https://<project>.ddev.site:3000` | Browser UI |
| GrowthBook UI (HTTP) | `http://<project>.ddev.site:3001` | Redirects / HTTP access |
| GrowthBook API (HTTPS) | `https://<project>.ddev.site:3100` | Browser / external API |
| GrowthBook API (HTTP) | `http://<project>.ddev.site:3101` | HTTP API |
| Internal API (`web` container) | `http://growthbook:3100` | Use from PHP/Node/Drupal inside `web` |

### PostgreSQL Data Warehouse

The add-on includes a `growthbook-warehouse` (`postgres:16-alpine`) service by default for GrowthBook experiment analysis and metrics:

| Setting | Value |
| --- | --- |
| Host | `growthbook-warehouse` |
| Port | `5432` |
| Database | `growthbook` |
| Username | `growthbook` |
| Password | `growthbook_dev_password` |

### MongoDB

GrowthBook's application metadata is stored in the `mongo` (`mongo:7`) service (`mongodb://root:growthbook_dev_password@mongo:27017/growthbook?authSource=admin`).

## Configuration & Customization

### Secrets (`.ddev/.env.growthbook`)

`JWT_SECRET` and `ENCRYPTION_KEY` are generated automatically in `.ddev/.env.growthbook` on install. Re-running `ddev add-on get` preserves existing values.

> **Note:** If you do not want local secrets committed to your repository, add `.ddev/.env.growthbook` to your project's root `.gitignore`.

### Overriding Images or Credentials

You can override default images or credentials by setting environment variables in `.ddev/.env` or `.ddev/.env.growthbook`:

| Variable | Default |
| --- | --- |
| `GROWTHBOOK_DOCKER_IMAGE` | `growthbook/growthbook:latest` |
| `GROWTHBOOK_MONGO_IMAGE` | `mongo:7` |
| `GROWTHBOOK_MONGO_USER` | `root` |
| `GROWTHBOOK_MONGO_PASSWORD` | `growthbook_dev_password` |
| `GROWTHBOOK_POSTGRES_IMAGE` | `postgres:16-alpine` |
| `GROWTHBOOK_WAREHOUSE_DB` | `growthbook` |
| `GROWTHBOOK_WAREHOUSE_USER` | `growthbook` |
| `GROWTHBOOK_WAREHOUSE_PASSWORD` | `growthbook_dev_password` |

### Disabling the PostgreSQL Warehouse

If you use an external data warehouse (e.g., BigQuery, Snowflake, or another Postgres instance) and don't need `growthbook-warehouse`, create `.ddev/docker-compose.growthbook_extras.yaml` with:

```yaml
services:
  growthbook:
    depends_on:
      mongo:
        condition: service_healthy
  growthbook-warehouse:
    profiles:
      - disabled
```

## Removal

```bash
ddev add-on remove growthbook
ddev restart
```

`ddev add-on remove growthbook` removes `#ddev-generated` files and `.ddev/.env.growthbook`. Persistent Docker volumes (`growthbook-mongo`, `growthbook-postgres`, `growthbook-uploads`) are preserved by default; to delete them as well:

```bash
docker volume rm ddev-<project>_growthbook-mongo ddev-<project>_growthbook-postgres ddev-<project>_growthbook-uploads
```

## Testing

Run the automated `bats` test suite locally (requires `ddev` and `bats`):

```bash
bats tests/test.bats --filter-tags '!release'
```
