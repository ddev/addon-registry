---
title: "tbkot/ddev-newrelic"
github_url: "https://github.com/tbkot/ddev-newrelic"
description: "New Relic integration for DDEV"
user: "tbkot"
repo: "ddev-newrelic"
repo_id: 1044927356
default_branch: "main"
tag_name: "0.3.0"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2025-08-26"
updated_at: "2026-12-16"
workflow_status: "unknown"
stars: 1
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/tbkot/ddev-newrelic/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/tbkot/ddev-newrelic/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/tbkot/ddev-newrelic)](https://github.com/tbkot/ddev-newrelic/commits)
[![release](https://img.shields.io/github/v/release/tbkot/ddev-newrelic)](https://github.com/tbkot/ddev-newrelic/releases/latest)

# DDEV New Relic

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Framework presets](#framework-presets)
- [Troubleshooting](#troubleshooting)

## Overview

This add-on integrates New Relic into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get tbkot/ddev-newrelic
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

- Create a [New Relic](https://newrelic.com) account. A free account is limited in data ingestion;
  see [New Relic pricing](https://newrelic.com/pricing).
- From the New Relic's control panel, get the Licence key from your Account -> API Keys.<br>
  Use the "Create a key" button and select `Ingest - Licence` as Key type.
- Configure DDEV with the credentials,
  `ddev config global --web-environment-add="NEWRELIC_LICENSE_KEY=<licence_key>"`.
  `NEWRELIC_APPNAME` is optional and defaults to the DDEV project name. It could be any alphanumeric string; New Relic will create a corresponding entity that can be
  found in the UI.<br>
  It’s easiest to do this globally, but you can do the same thing at the project level using
  `ddev config --web-environment-add`. Or create any `.env` file in `.ddev` directory with the corresponding variables.
- `ddev start`
- `ddev newrelic on` to enable, `ddev newrelic off` to disable, `ddev newrelic status` to see status

### Framework presets

A preset is a set of agent settings for local development. All presets trace every request, lower the query explain
threshold to 50 ms and enable code level metrics. Framework presets add framework settings on top.

```bash
ddev newrelic preset            # detect from the DDEV project type
ddev newrelic preset wordpress  # choose a preset
ddev newrelic preset list       # show available presets
ddev newrelic preset none       # back to the agent defaults
```

Available presets: `common`, `drupal`, `drupal7`, `wordpress`, `laravel`, `symfony`, `magento2`.

The choice is saved in `.ddev/newrelic/preset` and used on every `ddev newrelic on`. To change a preset, edit its file
in `.ddev/newrelic/presets` and remove the `#ddev-generated` line, so that add-on updates do not overwrite it.

### Pinning the agent version

The latest agent is installed by default. To pin a version, create `.ddev/docker-compose.newrelic-version.yaml`:

```yaml
services:
  web:
    build:
      args:
        NEWRELIC_AGENT_VERSION: "12.14.0.44"
```

Then run `ddev restart`.

Use the full four-part version number. Available versions are listed in the
[New Relic PHP agent archive](https://download.newrelic.com/php_agent/archive/).

A wrong value makes the web image build fail, so the project does not start. Look for one of these messages in the
build output:

| Message | Cause | Fix |
|---|---|---|
| `Invalid NEWRELIC_AGENT_VERSION '<value>'. Expected format: 12.14.0.44` | The value is not a four-part version number. | Correct the value. |
| `New Relic agent download failed (NEWRELIC_AGENT_VERSION='<value>', empty means latest).` | The version does not exist (404), or the download server is not reachable. | Check that the version is in the archive, and check your network connection. |

After the fix, run `ddev restart` again. To return to the latest version, delete
`.ddev/docker-compose.newrelic-version.yaml`.

## Troubleshooting

`NEWRELIC_LICENSE_KEY environment variable must be set`: check that the variable is set. If you set several variables
in `--web-environment-add`, do not put a space after the comma. Then run `ddev restart`.

The license key must be an `Ingest - Licence` key, not a `User` key.

To see the configured values, run this after `ddev newrelic on`:

```bash
ddev exec "php -i | grep -E 'newrelic.license|newrelic.appname'"
```

`ddev newrelic status` shows the result of the last connection to New Relic, such as a rejected license key. The
connection starts when PHP handles its first request after `ddev newrelic on`. For details, read the daemon log:

```bash
ddev exec cat /var/log/newrelic/newrelic-daemon.log
```

For errors from the PHP agent, read the agent log:

```bash
ddev exec cat /var/log/newrelic/php_agent.log
```

## Credits

**Contributed and maintained by [@tbkot](https://github.com/tbkot)**
