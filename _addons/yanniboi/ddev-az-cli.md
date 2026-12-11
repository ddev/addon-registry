---
title: "yanniboi/ddev-az-cli"
github_url: "https://github.com/yanniboi/ddev-az-cli"
description: "DDEV add-on that installs the Azure CLI (az) and authenticates it with an Azure DevOps PAT in the web container."
user: "yanniboi"
repo: "ddev-az-cli"
repo_id: 1479112865
default_branch: "main"
tag_name: "v1.1.0"
ddev_version_constraint: ">= v1.25.4"
dependencies: []
type: "contrib"
created_at: "2026-12-01"
updated_at: "2026-12-01"
workflow_status: "disabled"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/yanniboi/ddev-az-cli/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/yanniboi/ddev-az-cli/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/yanniboi/ddev-az-cli)](https://github.com/yanniboi/ddev-az-cli/commits)
[![release](https://img.shields.io/github/v/release/yanniboi/ddev-az-cli)](https://github.com/yanniboi/ddev-az-cli/releases/latest)

# DDEV Azure CLI

## Overview

This add-on installs the [Azure CLI](https://learn.microsoft.com/cli/azure/) (`az`) and its [Azure DevOps extension](https://learn.microsoft.com/azure/devops/cli/) in the [DDEV](https://ddev.com/) web container, and authenticates it with an Azure DevOps personal access token (PAT).

It adds two commands:

- `ddev az` runs `az` with any arguments.
- `ddev az-login` sets your default organization and project, and checks that the PAT works.

## Installation

```bash
ddev add-on get yanniboi/ddev-az-cli
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Authentication

1. [Create a PAT](https://learn.microsoft.com/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate) in Azure DevOps with the scopes you need, for example **Code (Read)** and **Work Items (Read)**.
2. `ddev add-on get` creates `.ddev/.env.web.az-cli.local` with commented-out placeholders. Open it in an editor, uncomment `AZURE_DEVOPS_EXT_PAT` and paste your token. DDEV loads the file into the web container, and its generated `.gitignore` keeps `.local` files out of version control. Reinstalling the add-on keeps an existing file.

   ```bash
   AZURE_DEVOPS_EXT_PAT=your-token
   ```

3. Restart DDEV and set your default organization (and, optionally, project):

   ```bash
   ddev restart
   ddev az-login https://dev.azure.com/my-org MyProject
   ```

   `ddev az-login my-org` works too. You can also uncomment `AZURE_DEVOPS_ORG` and `AZURE_DEVOPS_PROJECT` in the same env file and run `ddev az-login` with no arguments.

The Azure DevOps extension reads `AZURE_DEVOPS_EXT_PAT` on every command, so nothing else is stored and the token also reaches agent sandboxes and scripts that can't answer a prompt.

### Without the env file

If `AZURE_DEVOPS_EXT_PAT` isn't set, `ddev az-login` asks for the PAT without echoing it and runs `az devops login`. The container has no system keyring, so `az` stores the PAT in plain text in `.ddev/azure/azuredevops/personalAccessTokens`. Remove it with `ddev az devops logout`.

## Usage

```bash
ddev az devops project list
ddev az repos pr list --status active
ddev az boards work-item show --id 1234
ddev az pipelines runs list --top 5
```

`az` is also on `PATH` inside `ddev ssh` and `ddev exec`.

Azure resource commands (`az group list` and the like) need `az login` rather than a DevOps PAT. Use `ddev az login --use-device-code`, since the container has no browser.

## Persistence

The add-on sets `AZURE_CONFIG_DIR` to `.ddev/azure`, so the default organization, any stored login and other `az` config survive `ddev restart` and `ddev debug rebuild`. No other DDEV project can read it, but anything with access to your project directory can.

`.ddev/azure/.gitignore` ignores everything in that directory except itself. Commit it with the rest of `.ddev`, so teammates who clone the project get the same rule. `ddev add-on remove az-cli` deletes the directory and everything stored in it.

## What gets installed

| File | Purpose |
| ---- | ------- |
| `.ddev/web-build/Dockerfile.az-cli` | Installs `azure-cli` from Microsoft's apt repository, plus the `azure-devops` extension in `/opt/az-cli/extensions` |
| `.ddev/commands/web/az` | The `ddev az` command |
| `.ddev/commands/web/az-login` | The `ddev az-login` command |
| `.ddev/docker-compose.az-cli.yaml` | Sets `AZURE_CONFIG_DIR` and `AZURE_EXTENSION_DIR`, and turns off telemetry |
| `.ddev/azure/.gitignore` | Keeps the stored config and any PAT out of version control |
| `.ddev/.env.web.az-cli.local` | Created once with placeholders for the PAT and default organization and project. Not overwritten or removed by the add-on |

Microsoft doesn't publish an `azure-cli` package for every Debian release. When there is none for the web image's release (Debian trixie at the time of writing), the build uses the bookworm package, as Microsoft's own install script does.

DDEV caches the web image, so `az` stays at the version it was built with. Run `ddev debug rebuild` to pick up a new release. `az upgrade` won't work in the container.

## Removal

```bash
ddev add-on remove az-cli
ddev restart
```

## Contributing

Commits follow [Conventional Commits](https://www.conventionalcommits.org/), checked by [commitlint](https://commitlint.js.org/) in a husky `commit-msg` hook. Run `npm install` once to enable the hook.

Releases are automatic. After the `tests` workflow passes on `main`, [semantic-release](https://semantic-release.gitbook.io/) reads the commits since the last tag. A `feat:` commit makes a minor release, a `fix:` or `perf:` commit makes a patch release, and a `BREAKING CHANGE:` footer makes a major one. Other types do not release.

## Credits

**Contributed and maintained by [@yanniboi](https://github.com/yanniboi)**
