---
title: "brookemahoney/ddev-assistant-antigravity"
github_url: "https://github.com/brookemahoney/ddev-assistant-antigravity"
description: "This add-on integrates the Google Antigravity CLI (`agy`) into your [DDEV](https://ddev.com/) project's web container."
user: "brookemahoney"
repo: "ddev-assistant-antigravity"
repo_id: 1501204478
default_branch: "main"
tag_name: ""
ddev_version_constraint: ">= v1.25.6"
dependencies: []
type: "contrib"
created_at: "2026-12-17"
updated_at: "2026-12-17"
workflow_status: "unknown"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com) [![tests](https://github.com/brookemahoney/ddev-assistant-antigravity/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/brookemahoney/ddev-assistant-antigravity/actions/workflows/tests.yml?query=branch%3Amain) [![last commit](https://img.shields.io/github/last-commit/brookemahoney/ddev-assistant-antigravity)](https://github.com/brookemahoney/ddev-assistant-antigravity/commits) [![release](https://img.shields.io/github/v/release/brookemahoney/ddev-assistant-antigravity)](https://github.com/brookemahoney/ddev-assistant-antigravity/releases/latest)

# DDEV Assistant Antigravity

## Overview

This add-on integrates the Google Antigravity CLI (`agy`) into your [DDEV](https://ddev.com/) project's web container.

It puts the Antigravity CLI in the DDEV web container and shares your host Antigravity configuration by mounting:

- `~/.gemini/antigravity-cli`
- `~/.gemini/config`
- `~/.cache/antigravity`

## Installation

```bash
ddev add-on get brookemahoney/ddev-assistant-antigravity
ddev restart
```

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev exec agy` | Run Antigravity commands inside the web container |


Check the installed version:

```bash
ddev exec agy --version
```

## Configuration

The add-on mounts your host Antigravity configuration into the web container:

| Host Path | Container Path | Purpose |
| --------- | -------------- | ------- |
| `~/.gemini/antigravity-cli` | `~/.gemini/antigravity-cli` | CLI settings (`settings.json`), keybindings, `cache/last_conversations`, and updater state |
| `~/.gemini/config` | `~/.gemini/config` | Global configuration, including `hooks.json`, `mcp_config.json`, `plugins/`, and `projects/` |
| `~/.cache/antigravity` | `~/.cache/antigravity` | Installer staging/cache |

On first `ddev restart`, the add-on:
1. Installs Antigravity into the web container image at `/usr/local/bin/agy`
2. Ensures all mounted directories are owned by the web user (not root)

## Authentication

Logging in on the host does not automatically authenticate `agy` inside the container.

Documented alternatives:

- Run `agy login --no-browser` inside the container, or
- Use `GEMINI_API_KEY` with `"modelProvider": "gemini"` in `~/.gemini/antigravity-cli/settings.json`.

## Credits

**Contributed and maintained by [@brookemahoney](https://github.com/brookemahoney)**
