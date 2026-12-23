---
title: "plan2net/ddev-playwright"
github_url: "https://github.com/plan2net/ddev-playwright"
description: "Run Playwright in DDEV's web container with browsers in a Playwright WebSocket sidecar"
user: "plan2net"
repo: "ddev-playwright"
repo_id: 1500784136
default_branch: "main"
tag_name: "v0.1.1"
ddev_version_constraint: ">= v1.25.2"
dependencies: []
type: "contrib"
created_at: "2026-12-17"
updated_at: "2026-12-17"
workflow_status: "disabled"
stars: 0
---

# DDEV Playwright

Run Playwright and npm in DDEV's web container, with browsers in an official Playwright sidecar. Multiple workers connect concurrently over WebSocket. Browser dependencies stay out of the web image.

## Approach

Most DDEV Playwright add-ons either install browsers into DDEV's `web` container or run the entire test suite inside a separate Playwright container. This add-on splits the two: `@playwright/test` runs in `web` (`PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1`) and connects over WebSocket (`ws://playwright:3000/`) to an official `mcr.microsoft.com/playwright` sidecar running `playwright run-server`.

- **Clean `web` image:** Browser binaries and OS/GUI libraries stay out of `web`, keeping project image builds fast and small.
- **Full access to DDEV tools:** Tests execute directly in `web` alongside PHP, Composer, framework CLIs, `mariadb`/`psql`, `DDEV_*` environment variables, and `web`'s Node version. The sidecar does not mount your application source or `node_modules`.
- **Browser-only platform pinning:** Pin only the browser container to `linux/amd64` or `linux/arm64` to match CI screenshots while keeping `web` native. Under QEMU emulation, Chromium automatically receives `--no-zygote` without affecting native or Rosetta runs.
- **Trusted local HTTPS:** DDEV's `mkcert` CA is installed for Chromium, Firefox, and WebKit so certificate validation stays enabled.
- **On-demand viewers:** Playwright UI mode, HTML reports, and Trace Viewer are exposed through DDEV's HTTPS router on demand.

Note: Playwright's WebSocket server requires exact version parity between `@playwright/test` and the browser image (checked before every run and kept in sync with `ddev playwright-upgrade`), and interactive debugging uses Playwright UI mode and Trace Viewer rather than headed browser windows.

## Installation

For projects using the TYPO3 toolkit, first follow the [port configuration instructions below](#typo3-playwright-toolkit).

```sh
ddev add-on get plan2net/ddev-playwright
ddev restart
ddev playwright-install
```

The installer asks for the test directory (default `tests/playwright`), optional initialization, Playwright version, and browser platform (`native`, `linux/amd64`, or `linux/arm64`). Pin the browser platform when screenshots must match CI. The runner uses the web container's Node version and architecture.

The initializer creates an ESM package with `DDEV_PRIMARY_URL` as `baseURL`. DDEV's CA is trusted by Chromium, Firefox and WebKit; certificate validation stays enabled.

## Commands

See the [command reference](https://github.com/plan2net/ddev-playwright/blob/main/playwright/commands.md). Tests, dependencies, snapshot approval, UI and reports are native DDEV web commands. Configuration and upgrades stay host commands because they configure and restart DDEV; version checks execute in web. The sidecar only serves browsers.

- `ddev playwright-reference` reruns selected tests with `--update-snapshots=all`.
- `ddev playwright-approve` copies actual screenshots from the last failed run over their matching references without rerunning tests.
- `ddev playwright-report` serves the report in the foreground; stop it with Ctrl-C. `--print-url` only prints its URL.
- `ddev playwright-test --ui` serves UI mode.
- `ddev playwright-test show-trace <trace.zip>` serves a saved trace.

Viewers use the project's primary hostname with HTTPS ports 3000 (UI), 9323 (report), and 9325 (trace). HTTP uses 3001, 9324, and 9326. DDEV provides routing and certificates through `web_extra_exposed_ports`.

Viewers start on demand. Their internal web ports are 3000, 9323 and 9325. The browser server's port 3000 is in the separate sidecar.

## TYPO3 Playwright Toolkit

The [toolkit](https://github.com/plan2net/typo3-playwright-toolkit) declares the same viewer ports in `config.playwright-toolkit.yaml`. DDEV rejects duplicate mappings across config files.

Before installing the second add-on, create or replace `.ddev/config.playwright-viewers.yaml` with just:

```yaml
# Viewer ports are provided by config.playwright-toolkit.yaml.
```

This disables this add-on's port declarations and removes its generated marker. Commit this project-owned file; DDEV preserves it when installing or updating this add-on. Leave the toolkit's file unchanged. If an install or update has already produced a duplicate-port error, make this edit and retry the command. Deleting the file alone is insufficient: a later add-on update would recreate it.

Then install and set up the toolkit, keeping its `ddev playwright` command:

```sh
ddev composer require --dev plan2net/playwright-toolkit
ddev add-on get https://github.com/plan2net/typo3-playwright-toolkit/releases/latest/download/ddev-typo3-playwright-toolkit.tar.gz
ddev restart
ddev playwright setup
# Complete the project configuration printed by setup.
ddev playwright-install
ddev playwright doctor
ddev playwright test
```

If the browser add-on is not installed yet, install it using the instructions above before `playwright-install`. Browser downloads in web are disabled automatically.

With the toolkit installed, `playwright-test`, `playwright-reference`, and `playwright-report` delegate to its web command. Test preparation, asset builds and cleanup therefore work through either spelling. `playwright-test --ci` sets `CI=1`. Use `ddev playwright ui` for UI mode; `ddev playwright-test --ui` delegates to it. Its `setup`, `prepare`, `doctor`, `clean`, `inspect`, `replay`, `approve`, `trace` commands remain available through `ddev playwright`. Toolkit `approve` reruns tests; the hyphenated add-on `playwright-approve` retains its copy-only behavior.

If you later remove the toolkit, delete the comment-only `config.playwright-viewers.yaml`, reinstall this add-on, and restart DDEV to restore standalone viewer ports.

## Configuration

`.ddev/.env.playwright` selects `PLAYWRIGHT_VERSION`, `PW_TEST_DIR` and `PW_REPORT_DIR` (standalone report path). The toolkit uses its own report configuration. Match the toolkit's test directory when installing both add-ons.

Web receives `PW_TEST_CONNECT_WS_ENDPOINT=ws://playwright:3000/` and `PW_TEST_CONNECT_EXPOSE_NETWORK=*`. Dependencies live in the configured test directory; browsers do not need access to them or the application source. Database access uses DDEV's existing web tools.

### QEMU and Docker Desktop Rosetta

The sidecar wraps bundled Chromium and Chromium Headless Shell launches. When `/proc/thread-self/exe` identifies QEMU, the launcher adds `--no-zygote` to avoid Chromium's startup crash. Native and Rosetta launches keep their original arguments. This applies to every browser client, including the TYPO3 toolkit's tests and doctor, without project flags, launch options or `run-server --unsafe`.

On Apple Silicon, Docker Desktop's **Settings → General → Use Rosetta for x86_64/amd64 emulation on Apple Silicon** selects Rosetta when using the **Apple Virtualization framework**. See [Docker's settings documentation](https://docs.docker.com/desktop/settings-and-maintenance/settings/#general). Keep the browser platform pinned to `linux/amd64` when matching AMD64 CI screenshots; the add-on detects the actual emulator inside that container.

## Tests

```sh
./tests/smoke.sh
./tests/smoke.sh postgres:18
```

The smoke test creates and deletes a temporary DDEV project. It checks all three browsers, HTTPS, parallel workers, snapshots, port routing for the viewers, UI WebSockets, version alignment, and toolkit command delegation.
