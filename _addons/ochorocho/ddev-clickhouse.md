---
title: "ochorocho/ddev-clickhouse"
github_url: "https://github.com/ochorocho/ddev-clickhouse"
description: "ClickHouse add-on for DDEV"
user: "ochorocho"
repo: "ddev-clickhouse"
repo_id: 1505866860
default_branch: "main"
tag_name: "v1.0.0"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-12-21"
updated_at: "2026-12-21"
workflow_status: "success"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/ochorocho/ddev-clickhouse/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/ochorocho/ddev-clickhouse/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/ochorocho/ddev-clickhouse)](https://github.com/ochorocho/ddev-clickhouse/commits)
[![release](https://img.shields.io/github/v/release/ochorocho/ddev-clickhouse)](https://github.com/ochorocho/ddev-clickhouse/releases/latest)

# DDEV ClickHouse

## Overview

[ClickHouse](https://clickhouse.com/) is a column-oriented database for analytics. This add-on integrates it into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get ochorocho/ddev-clickhouse
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev clickhouse-client` | Open an interactive SQL shell (alias: `ddev clickhouse`) |
| `ddev clickhouse-client --query "SHOW TABLES"` | Run a single query |
| `ddev clickhouse-client < dump.sql` | Run a SQL file |
| `ddev launch :8124/play` | Open the built-in web SQL UI |
| `ddev describe` | View service status and used ports |
| `ddev logs -s clickhouse` | Check ClickHouse logs |

In scripts, add `</dev/null` to `--query "INSERT ... VALUES ..."`. `clickhouse-client` also reads rows from stdin for inserts and waits if stdin stays open.

### Connection

Database, user and password are all `db`.

| From | Protocol | Address |
| ---- | -------- | ------- |
| Web container | HTTP | `http://clickhouse:8123` |
| Web container | Native TCP | `clickhouse:9000` |
| Host | HTTP | `http://<project>.ddev.site:8123` |
| Host | HTTPS | `https://<project>.ddev.site:8124` |

The native port is not published to the host. Desktop clients such as DBeaver or DataGrip can use the HTTP(S) address.

### Initial data

Put `*.sql`, `*.sql.gz` or `*.sh` files in `.ddev/clickhouse/initdb.d/`. Make `*.sh` files executable (`chmod +x`). They run in alphabetical order, once, when the ClickHouse volume is empty. SQL runs in the `default` database, so start your files with `USE db;`.

### Resetting the data

Data is kept in the `<project>_clickhouse` Docker volume. It is not part of `ddev snapshot`. To start over (this deletes all ClickHouse data of the project):

```bash
ddev stop
docker volume rm <project>_clickhouse
ddev start
```

## Advanced Customization

### Configuration

| File | Purpose |
| ---- | ------- |
| `.ddev/clickhouse/config.xml` | [Server settings](https://clickhouse.com/docs/operations/server-configuration-parameters/settings) |
| `.ddev/clickhouse/users.xml` | [Query settings](https://clickhouse.com/docs/operations/settings/settings) and profiles |

Remove the `#ddev-generated` line from a file you change, so updates don't overwrite it, then run `ddev restart`.

By default, ClickHouse's internal profiling tables (`system.trace_log`, `system.metric_log`, ...) are turned off to save disk and CPU.

### Docker image

```bash
ddev dotenv set .ddev/.env.clickhouse --clickhouse-docker-image="clickhouse/clickhouse-server:26.8-alpine"
ddev add-on get ochorocho/ddev-clickhouse
ddev restart
```

Make sure to commit the `.ddev/.env.clickhouse` file to version control. Going back to an older ClickHouse version with existing data may not work; reset the data first.

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `CLICKHOUSE_DOCKER_IMAGE` | `--clickhouse-docker-image` | `clickhouse/clickhouse-server:26.8` |

## Credits

**Contributed and maintained by [@ochorocho](https://github.com/ochorocho)**
