---
title: "MurzNN/ddev-agent-package-manager"
github_url: "https://github.com/MurzNN/ddev-agent-package-manager"
description: "APM - Agent Package Manager installation for DDEV project"
user: "MurzNN"
repo: "ddev-agent-package-manager"
repo_id: 1508460025
default_branch: "main"
tag_name: "v1.0.0"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-12-23"
updated_at: "2026-12-23"
workflow_status: "unknown"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/MurzNN/ddev-agent-package-manager/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/MurzNN/ddev-agent-package-manager/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/MurzNN/ddev-agent-package-manager)](https://github.com/MurzNN/ddev-agent-package-manager/commits)
[![release](https://img.shields.io/github/v/release/MurzNN/ddev-agent-package-manager)](https://github.com/MurzNN/ddev-agent-package-manager/releases/latest)

# DDEV Agent Package Manager

## Overview

This add-on installs [Microsoft APM (Agent Package Manager)](https://microsoft.github.io/apm/) into your [DDEV](https://ddev.com/) project.

APM is the dependency manager for agent skills, plugins, and MCP servers. This add-on builds the `apm` CLI into the DDEV web image so you can manage those packages from the project container.

## Installation

```bash
ddev add-on get MurzNN/ddev-agent-package-manager
ddev restart
```

The add-on installs APM during the web image build with:

```dockerfile
RUN curl -sSL https://aka.ms/apm-unix | sh -s -- --prefix /usr/local
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev apm` | Run APM from within the web container |
| `ddev apm --version` | Show the installed APM version |
| `ddev apm --help` | Show APM help |

Please refer to the documentation at [microsoft.github.io/apm](https://microsoft.github.io/apm/).

APM downloads packages from git repositories, and the DDEV web image already includes git.

## Credits

**Contributed and maintained by [@MurzNN](https://github.com/MurzNN)**
