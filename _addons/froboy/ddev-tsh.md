---
title: "froboy/ddev-tsh"
github_url: "https://github.com/froboy/ddev-tsh"
description: "DDEV integration with Teleport and tsh."
user: "froboy"
repo: "ddev-tsh"
repo_id: 1025009597
default_branch: "main"
tag_name: "v0.1.9"
ddev_version_constraint: ">= v1.24.3"
dependencies: ["MurzNN/ddev-kubernetes"]
type: "contrib"
created_at: "2025-07-23"
updated_at: "2026-12-28"
workflow_status: "disabled"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/froboy/ddev-tsh/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/froboy/ddev-tsh/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/froboy/ddev-tsh)](https://github.com/froboy/ddev-tsh/commits)
[![release](https://img.shields.io/github/v/release/froboy/ddev-tsh)](https://github.com/froboy/ddev-tsh/releases/latest)

# DDEV Tsh

## Overview

This add-on integrates [Teleport](https://goteleport.com/) and its command line tool, [tsh](https://goteleport.com/docs/connect-your-client/tsh/) into your [DDEV](https://ddev.com/) project.

Teleport is an open-source platform that provides secure access to SSH, Kubernetes, databases, and internal applications. The `tsh` command allows users to connect to infrastructure via Teleport and manage their resources. If your infrastructure is behind a Teleport proxy, this add-on allows you to:

- use `tsh` commands directly within your DDEV project, and 
- configure [drush aliases](https://www.drush.org/latest/site-aliases/#kubernetes) to connect to remote environments.

## Installation

It is recommended to use this add-on in conjunction with the [DDEV Kubernetes add-on](https://github.com/MurzNN/ddev-kubernetes). If you have [DDEV >=1.24.8](https://github.com/ddev/ddev/releases/tag/v1.24.8) this will be done automagically! If not, please install it first:

```shell
 ddev add-on get MurzNN/ddev-kubernetes
```

To install the `ddev-tsh` add-on, run the following command in your DDEV project directory:

```shell
 ddev add-on get froboy/ddev-tsh
```

During installation, you will be asked to input your Teleport configuration:

- username
- teleport base url (e.g. `teleport.example.com`)
- k8s cluster base name (if applicable). 

You can skip any if you don't need them or don't know them yet.

After installation, adjust any files for your project needs. Remove `#ddev-generated` from any files that you edit, as they will be overwritten on the next `ddev restart`.

As always, after install or modifying any config, run:

```shell
 ddev restart
```

## Usage

| Command                 | Description                                                                              |
|-------------------------|------------------------------------------------------------------------------------------|
| `ddev tsh`              | Passthrough for the [tsh](https://goteleport.com/docs/reference/cli/tsh/) command        |
| `ddev tsh-login [<env>]`| Log in to a Teleport server and connect to a k8s cluster (interactive prompt by default).|
| `ddev tsh-login --op [<env>]` | Same, but pulls password + TOTP from 1Password for unattended login.   |

## Advanced Customization

### Teleport client version

When the web image is built, the add-on asks your Teleport proxy (`TELEPORT_BASE` in `.ddev/.env.web`) for its version and installs the matching `tsh`. If no proxy is configured, it installs the latest GitHub release, which may not match your proxy.

The version is only checked when the image is built, and `ddev tsh-login` warns you if the major versions no longer match. After your proxy is upgraded, rebuild the image:

```shell
 ddev utility rebuild
```

On older DDEV versions without that command, use `ddev debug rebuild`.

If a proxy is configured but can't be reached, the build fails. To build without contacting the proxy, for example when you are not connected to a required VPN, set the version yourself:

```shell
 ddev dotenv set .ddev/.env.web --teleport-version=18.11.10
 ddev restart
```

To go back to matching the proxy, remove `TELEPORT_VERSION` from `.ddev/.env.web` and rebuild the image as above. A `TELEPORT_VERSION` exported in your host shell takes precedence over the one in `.ddev/.env.web`.

### SSH agent

By default, this add-on sets `TELEPORT_ADD_KEYS_TO_AGENT=no`, so `tsh` does not load its keys into your SSH agent. Some agents, such as 1Password's, refuse new keys, which makes `tsh` fail with `failed to add one or more keys to the agent`. `tsh` still uses the keys in its own directory.

If your workflow relies on Teleport keys being in the agent, set it back to `auto` (the `tsh` default) and restart:

```shell
 ddev dotenv set .ddev/.env.web --teleport-add-keys-to-agent=auto
 ddev restart
```

If `TELEPORT_ADD_KEYS_TO_AGENT` is exported in your host shell when the project starts, that value replaces the `no` default. A value in `.ddev/.env.web` takes precedence over both. Setting it under `web_environment` in `.ddev/config.yaml` or `.ddev/config.local.yaml` has no effect, because this add-on's own entry replaces it.

### Drush aliases

If you are using drush aliases, you will want to set up a drush alias using `kubectl` to connect to your Teleport cluster. 

For example, in `drush/sites/example.site.yml`:
```yaml
my-site-k8s-dev:
  kubectl:
    namespace: "${env.CUSTOMER_NAME}-dev"
    resource: 'deploy/${env.CUSTOMER_NAME}-dev'
    container: 'php'
    tty: true
    interactive: true
  paths:
    drush-script: /path/to/project/vendor/bin/drush
  uri: "https://k8s.${env.CUSTOMER_NAME}-dev.example.net/"
  ```

Please note that `tty` and `interactive` are set to `true` to allow for interactive commands via `tsh` in the container.

## Credits

**Contributed and maintained by [@froboy](https://github.com/froboy) for [ImageX](https://imagexmedia.com/)**
