---
title: "Schnoop/ddev-deployer"
github_url: "https://github.com/Schnoop/ddev-deployer"
description: ""
user: "Schnoop"
repo: "ddev-deployer"
repo_id: 1507303431
default_branch: "main"
tag_name: "v1.0.0"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-12-22"
updated_at: "2026-12-22"
workflow_status: "success"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/Schnoop/ddev-deployer/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Schnoop/ddev-deployer/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/Schnoop/ddev-deployer)](https://github.com/Schnoop/ddev-deployer/commits)
[![release](https://img.shields.io/github/v/release/Schnoop/ddev-deployer)](https://github.com/Schnoop/ddev-deployer/releases/latest)

# DDEV Deployer

## Overview

This add-on installs [Deployer](https://deployer.org) into the web container of your [DDEV](https://ddev.com/) project, in a version you choose per project. Your `composer.json` and `vendor/` stay untouched.

## Installation

```bash
ddev add-on get Schnoop/ddev-deployer
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control, including `.ddev/.env.deployer`. Your teammates then only need to run `ddev restart`.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev auth ssh` | Make your SSH keys available in the container |
| `ddev dep --version` | Show the installed Deployer version |
| `ddev dep deploy stage=staging` | Run a deployment |

`ddev dep` always runs the version installed by this add-on, even if there is another one in `vendor/bin/dep`.

## Configuration

To use another Deployer version:

```bash
ddev dotenv set .ddev/.env.deployer --deployer-version=8.0.5
ddev restart
```

| Variable | Flag | Set on installation |
| -------- | ---- | ------------------- |
| `DEPLOYER_VERSION` | `--deployer-version` | `7.5.12` |

- Use a full version (`7.5.12` or `v7.5.12`), not `7.5` or `latest`, so that everyone on the team runs the same one. See the [Deployer releases](https://github.com/deployphp/deployer/releases).
- If you also deploy from CI, use the same version there.
- Deployer 8 needs PHP 8.3 or later in your project.
- Installing the add-on again keeps the configured version.

## Removal

```bash
ddev add-on remove deployer
ddev restart
```

This also deletes `.ddev/.env.deployer`.

## Credits

**Contributed and maintained by [@Schnoop](https://github.com/Schnoop)**
