---
title: "mxr576/ddev-pi"
github_url: "https://github.com/mxr576/ddev-pi"
description: "DDEV addon for pi.dev, which is a minimal terminal coding harness."
user: "mxr576"
repo: "ddev-pi"
repo_id: 1250983207
default_branch: "main"
tag_name: "1.0.0-rc9"
ddev_version_constraint: ">= v1.25.2"
dependencies: ["trebormc/ddev-ai-ssh"]
type: "contrib"
created_at: "2026-05-27"
updated_at: "2026-12-11"
workflow_status: "disabled"
stars: 1
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/mxr576/ddev-pi/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/mxr576/ddev-pi/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/mxr576/ddev-pi)](https://github.com/mxr576/ddev-pi/commits)
[![release](https://img.shields.io/github/v/release/mxr576/ddev-pi)](https://github.com/mxr576/ddev-pi/releases/latest)

# DDEV add-on for Pi Coding Agent

This DDEV add-on provides a fully containerized, isolated environment for the [Pi Coding Agent](https://pi.dev).

## Architecture & security

- **Full isolation:** The agent runs in a dedicated sidecar container. The host machine's `~/.pi` directory is explicitly *not* mounted, so agent state is scoped strictly to the project and avoids cross-contamination with your host environment.
- **Project access:** The project root is mounted at `/var/www/html` with read/write permissions, allowing Pi to interact with your codebase.
- **Network:** The agent is isolated within the DDEV project network.
- **Sensitive data:** No host-level sensitive directories (e.g., `~/.ssh`) are mounted.
- **Offline by default:** `PI_OFFLINE=1` is set to block all Pi-initiated outbound network traffic that is not required for normal agent use — this includes background model-catalog refreshes, version checks, package-update probes, install telemetry, automatic tool downloads, and silent bug-report uploads. `PI_SKIP_VERSION_CHECK=1` and `PI_TELEMETRY=0` are set alongside it for defence-in-depth, independently preventing version checks and telemetry even if `PI_OFFLINE` is overridden. Set `PI_OFFLINE=0` in your DDEV project configuration to restore internet access (e.g., to contact an external LLM provider API directly). See the [Offline Mode section of the Architecture document](https://github.com/mxr576/ddev-pi/blob/main/docs/architecture.md#offline-mode-pi_offline1) for the full breakdown.
- **Supply-chain:** Pi is installed via `npm ci --ignore-scripts` using upstream's official release `package-lock.json`, cryptographically pinning all direct and transitive dependencies at image build time. The agent version is controlled by the `PI_VERSION` build argument, which defaults to `latest`. **Lock `PI_VERSION` to an exact version** for reproducible, tamper-resistant builds — see [Pi installation method & supply-chain hardening](https://github.com/mxr576/ddev-pi/blob/main/docs/SECURITY.md#5-pi-installation-method--supply-chain-hardening).

For a detailed diagram and breakdown of the system's components and security boundaries, please see the [Architecture document](https://github.com/mxr576/ddev-pi/blob/main/docs/architecture.md).

> [!WARNING]
> While process isolation is provided by the container, running coding agents on a local read-write workspace carries inherent security risks (such as prompt injection, credential leaks and host-execution escapes). Please see the [Security Advisory](https://github.com/mxr576/ddev-pi/blob/main/docs/SECURITY.md) to understand these risks and learn how to harden your setup.

## Requirements

- DDEV >= v1.25.2
- The [`trebormc/ddev-ai-ssh`](https://github.com/trebormc/ddev-ai-ssh) add-on (installed automatically as a dependency)
- **Optional:** `python3` installed on the host machine (recommended for universal host clipboard integration across all terminals and arbitrary payload sizes; if omitted, clipboard sync falls back to terminal OSC 52)

## Installation

```bash
ddev add-on get mxr576/ddev-pi
ddev restart && ddev start --profiles=pi
```

## Updating

When updating this add-on (or changing files that affect the Pi Docker image), a standard `ddev restart` or `ddev restart --no-cache` will **not** rebuild the Pi container image because the Pi service is gated behind an optional Docker Compose profile (tracked in [ddev/ddev#8817](https://github.com/ddev/ddev/issues/8817)).

To update the add-on and properly rebuild and restart the Pi service:

```bash
ddev add-on get mxr576/ddev-pi
ddev debug rebuild -s pi
ddev restart && ddev start --profiles=pi
```

> **Note:** `ddev debug rebuild -s <service>` (or its alias `ddev utility rebuild -s <service>`) for profile-gated services requires DDEV >= v1.25.3 ([ddev/ddev#8463](https://github.com/ddev/ddev/pull/8463)). Following up with `ddev restart && ddev start --profiles=pi` ensures all project containers and profile services restart cleanly together (see [ddev/ddev#7904](https://github.com/ddev/ddev/issues/7904)).

## Usage

The Pi agent runs as a DDEV service under the `pi` profile. You must start DDEV with that profile active.

1. Start DDEV with the Pi profile enabled:
   ```bash
   ddev start --profiles=pi
   ```
2. Run Pi commands via the `ddev pi` wrapper:
   ```bash
   ddev pi [command]
   ```

Example:

```bash
ddev pi status
```

> **Note:** The `ddev pi` command is a thin wrapper that runs `ddev exec --service=pi pi "$@"` inside the sidecar container. The container's working directory is `/var/www/html` (your project root).

## Configuration

Default configurations are initialized in your project's `.pi/` directory during installation (`settings.json` is copied from the add-on defaults). Modify `settings.json` there to configure providers and agent preferences.

> **Note:** Re-running `ddev add-on get` will not overwrite an existing `.pi/` directory. Defaults are only copied when `.pi/` is empty.

## Extensibility

This add-on provides several ways to customize the container environment, register custom web container tools, manage Pi extensions, and easily install AI skills:

- **Web Toolchain & Custom Tools:** Standard web development tools (`php`, `composer`, `drush`, `phpunit`, `phpstan`, `phpcs`, `phpcbf`, `behat`, `yarn`, and `npm`) automatically proxy over SSH to the DDEV `web` container via `ddev-web-proxy`, resolving `vendor/bin/<tool>` when present or falling back to `$PATH` in `web`. You can declaratively register project-specific tools (such as `pest` or `rector`) without modifying addon-managed files:
  1. List tool names in `.ddev/pi/web-tools` (one per line; `#` comments allowed, commit to VCS).
  2. Symlink each tool to `/usr/local/bin/ddev-web-proxy` in `${HOME}/.local/bin` via an `.ddev/pi/entrypoint.d/` hook (no image rebuild required).
  3. Provision the binary in `web` via Composer (`vendor/bin/`), DDEV `hooks.post-start`, or `.ddev/web-build/Dockerfile`.
  See [Registering Custom Web Tools](https://github.com/mxr576/ddev-pi/blob/main/docs/extensions.md#registering-custom-web-tools) for full details and examples.
- **Container & Agent Extensions:** To extend or customize the container environment, DDEV hooks (`build.d/`, `bashrc.d/`, `entrypoint.d/`), and Pi extensions, see the [Extensibility document](https://github.com/mxr576/ddev-pi/blob/main/docs/extensions.md).
- **AI Skills:** To easily install, manage, and configure AI skills, see the [AI Skills document](https://github.com/mxr576/ddev-pi/blob/main/docs/skills.md).

## Experimental Host Clipboard Integration

This add-on features a cross-platform clipboard integration that bridges the containerized Pi Coding Agent to your host system's clipboard using a hybrid strategy:

1. **Shared Volume File Bridge (Default):**
   When `python3` is available on your host, using the `/copy` command writes payload content to a temporary pending file inside the shared workspace volume (`.ddev/pi/.clipboard_pending`). A lightweight, background Python daemon (`pi/clipboard-helper.py`) running on your host monitors this file, copies its contents to your host clipboard using native system utilities (`pbcopy`, `clip.exe`, `powershell.exe`, or `wl-copy`/`xclip`), and deletes the file.
   * **Advantages:** Universal terminal compatibility (including macOS Terminal.app and GNOME Terminal) and unlimited payload sizes (handles large code files and transcripts without truncation).

2. **Terminal OSC 52 Fallback (Zero Host Dependencies):**
   If `python3` is not found on your host machine, `ddev pi` automatically falls back to Pi's native remote session clipboard support (`PI_CLIPBOARD_OSC52=1`). Copied text is emitted directly through standard ANSI OSC 52 terminal escape sequences to your host terminal.
   * **Requirements:** Requires an OSC 52-compatible terminal emulator (such as Ghostty, iTerm2, Windows Terminal, Kitty, WezTerm, or Alacritty). Payloads are capped by Pi at ~75 KB (`100,000` base64 characters).

You can explicitly force or disable OSC 52 sync at any time by setting `PI_CLIPBOARD_OSC52=1` or `PI_CLIPBOARD_OSC52=0`.

### OS Support & Feedback

Since clipboard tools vary depending on your host OS and available terminal utilities, this feature is currently marked as **experimental**. We welcome your feedback, bugs, and success stories for different operating systems!

- **macOS:** Fully supported and tested using native `pbcopy`.
- **Windows (WSL/native):** Fully supported and tested using `clip.exe` / PowerShell.
- **Linux (X11/Wayland):** Fully supported and tested using `wl-copy`, `xclip`, or `xsel`.

*If clipboard sharing is not working on your host, check the log file at `.ddev/pi/clipboard.log` for debugging details.*

## Uninstalling

```bash
ddev addon remove pi
```

The `.pi/` folder in your project root and the `pi-agent` Docker volume are **not** removed automatically. Clean them up manually if needed:

```bash
# Remove the project Pi configuration
rm -rf .pi/

# Remove the named Docker volume
docker volume rm ddev-<your-project-name>-pi-agent
```

## Credits

Contributed and maintained by [@mxr576](https://github.com/mxr576). The initial proof of concept and early development were sponsored by [Pronovix](https://pronovix.com).
