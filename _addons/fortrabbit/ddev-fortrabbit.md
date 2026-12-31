---
title: "fortrabbit/ddev-fortrabbit"
github_url: "https://github.com/fortrabbit/ddev-fortrabbit"
description: "Experimental: ddev pull fortrabbit, the database and uploads of a fortrabbit environment into DDEV"
user: "fortrabbit"
repo: "ddev-fortrabbit"
repo_id: 1486828066
default_branch: "main"
tag_name: "v0.6.1"
ddev_version_constraint: ">= v1.25.2"
dependencies: []
type: "contrib"
created_at: "2026-12-07"
updated_at: "2026-12-29"
workflow_status: "disabled"
stars: 1
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/fortrabbit/ddev-fortrabbit/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/fortrabbit/ddev-fortrabbit/actions/workflows/tests.yml?query=branch%3Amain)
[![release](https://img.shields.io/github/v/release/fortrabbit/ddev-fortrabbit)](https://github.com/fortrabbit/ddev-fortrabbit/releases/latest)

# DDEV fortrabbit

`ddev pull fortrabbit` and `ddev push fortrabbit` for PHP apps hosted on [fortrabbit](https://www.fortrabbit.com): they copy the database and the upload folders between a fortrabbit environment and a local [DDEV](https://ddev.com) project. For Craft CMS projects, the add-on takes the place of Craft Copy.

> [!NOTE]
> **Early version, written with [Claude Code](https://claude.com/claude-code).** Commands may still change. Try the first push on a staging environment, and report problems in the [issues](https://github.com/fortrabbit/ddev-fortrabbit/issues).

## About

Every step runs on the local computer with the [frbit CLI](https://docs.fortrabbit.com/platform/automation/cli):

| | Database | Upload folders |
| --- | --- | --- |
| `ddev pull fortrabbit` | `frbit db pull`, imported into DDEV | `frbit files pull` for each folder in `upload_dirs` |
| `ddev push fortrabbit` | exported from DDEV, `frbit db push` | `frbit files push` for each folder in `upload_dirs` |

Changed files are overwritten, none are deleted. Neither command moves the code, which is deployed from Git. The add-on stores no credentials.

## Requirements

- DDEV 1.25.2 or later
- frbit 1.26 or later, signed in, with an SSH key on the fortrabbit account
- MySQL in DDEV to push the database; pulling also works with MariaDB. PostgreSQL is not supported

## Installation

```shell
ddev add-on get fortrabbit/ddev-fortrabbit
```

Commit the `.ddev` folder. The message after the install lists the missing steps.

## Setup

1. [Install the frbit CLI](https://docs.fortrabbit.com/platform/automation/cli/install) and sign in: `frbit auth login`. Without a system keychain, for example on headless Linux, set a personal API token as `FRBIT_TOKEN` instead.
2. Add the SSH key to the fortrabbit account, if it is not there yet: `frbit ssh-keys add`.
3. In the project root, link the environment: `frbit link <env-id>`. A repository connected to a fortrabbit app needs no link.
4. Tell DDEV where the uploads live, relative to the docroot, then restart. In Craft CMS, the filesystems of the volumes set them. List every one; without them, only the database is copied:

   ```shell
   ddev config --upload-dirs=<folder>[,<folder>]
   ddev restart
   ```

## Usage

```shell
ddev pull fortrabbit                # database and upload folders from the environment
ddev push fortrabbit                # database and upload folders to the environment
ddev push fortrabbit --skip-files   # database only
ddev push fortrabbit --skip-db      # upload folders only
```

To use another environment than the linked one, pass its ID: `ddev push fortrabbit --environment=FORTRABBIT_ENVIRONMENT=<env-id>`.

## Good to know

- fortrabbit runs MySQL, DDEV defaults to MariaDB. Switch an existing project with `ddev utility migrate-database mysql:8.4`.
- On Windows, copying files needs WSL2. Without WSL2, add `--skip-files`.
- SSH can drop once on a freshly created environment. Run the command again.
- A push shows the environment ID and asks to continue, then frbit asks to type the ID. `-y` skips the first question. Without a terminal, for example in CI, add `-y --environment=FORTRABBIT_CONFIRM=<env-id>`; on a terminal, frbit always asks.
- Before a database push, frbit backs up the environment's database to `/data/home/`. The database goes first: when the files fail after it, run `ddev push fortrabbit --skip-db`.
- To keep local changes to `.ddev/providers/fortrabbit.yaml`, delete its first line (`#ddev-generated`). Otherwise `ddev add-on get` replaces the file.

## Credits

Maintained by [fortrabbit](https://github.com/fortrabbit). The code, the tests and this README are written with [Claude Code](https://claude.com/claude-code). Agents on different models review the code, nobody reviews it by hand. Automated tests check every code change in DDEV with a fake `frbit`. Before a release that changes the code, pull and push run against a fortrabbit trial environment.
