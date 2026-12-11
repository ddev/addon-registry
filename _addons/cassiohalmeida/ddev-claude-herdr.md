---
title: "cassiohalmeida/ddev-claude-herdr"
github_url: "https://github.com/cassiohalmeida/ddev-claude-herdr"
description: "DDEV add-on that makes Herdr recognize Claude Code running via ddev-claude-code"
user: "cassiohalmeida"
repo: "ddev-claude-herdr"
repo_id: 1487527221
default_branch: "main"
tag_name: "v1.0.0"
ddev_version_constraint: ">= v1.24.0"
dependencies: ["FreelyGive/ddev-claude-code"]
type: "contrib"
created_at: "2026-12-07"
updated_at: "2026-12-07"
workflow_status: "disabled"
stars: 0
---

[![tests](https://github.com/cassiohalmeida/ddev-claude-herdr/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/cassiohalmeida/ddev-claude-herdr/actions/workflows/tests.yml?query=branch%3Amain)
[![project is maintained](https://img.shields.io/maintenance/yes/2026.svg)](https://github.com/cassiohalmeida/ddev-claude-herdr/commits)

# ddev-claude-herdr

A DDEV add-on that makes [Herdr](https://herdr.dev) recognize Claude Code run
through [ddev-claude-code](https://github.com/FreelyGive/ddev-claude-code).

## The problem

Herdr identifies an agent by the pane's foreground process. With `ddev claude`
that process is `ddev`, not `claude`, so the pane shows no agent: no
working/idle/blocked indicator, no notifications, and `herdr agent` commands
can't target it. Herdr's Claude hook doesn't help either, because it runs inside
the container, where the Herdr socket and `HERDR_*` variables don't exist.

## How it works

The add-on installs a host command, `.ddev/commands/host/claude`. DDEV loads
project host commands before web commands, so it takes over `ddev claude` and
then runs ddev-claude-code's original in-container command unchanged.

Because it runs on the host, it can see the Herdr pane. Inside a Herdr pane it:

1. Claims the pane as a `claude` agent (`herdr pane report-agent`).
2. Starts a detached watcher that evaluates Herdr's own Claude screen rules
   (`herdr agent explain`) every 0.5s and reports changes: `working`, `blocked`
   (permission prompt) or `idle`.
3. Releases the pane (`herdr pane release-agent`) when `ddev claude` exits,
   including through Ctrl+C.

Outside Herdr, `ddev claude` behaves exactly as before. Nothing changes inside
the container.

## Installation

```sh
ddev add-on get cassiohalmeida/ddev-claude-herdr
```

This also installs `FreelyGive/ddev-claude-code` if it's missing.

## Requirements

- DDEV v1.24+
- Herdr 0.9+ on the host

## Removal

```sh
ddev add-on remove claude-herdr
```

## Limitations

- State comes from screen detection only. Claude's in-container hooks can't
  send session IDs to Herdr, so Herdr's session-resume feature doesn't apply.
