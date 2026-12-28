---
title: "bserem/ddev-eaglediff"
github_url: "https://github.com/bserem/ddev-eaglediff"
description: ""
user: "bserem"
repo: "ddev-eaglediff"
repo_id: 1477702547
default_branch: "main"
tag_name: ""
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-11-30"
updated_at: "2026-11-30"
workflow_status: "disabled"
stars: 0
---

[![tests](https://github.com/bserem/ddev-eaglediff/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/bserem/ddev-eaglediff/actions/workflows/tests.yml?query=branch%3Amain)
![project is maintained](https://img.shields.io/maintenance/yes/2026.svg)

# ddev-eaglediff

Runs [Eaglediff](https://github.com/GiorgosK/EagleDiff) visual regression tests
inside DDEV. You don't need Node.js, npm or Chrome on your computer: the add-on
adds an `eaglediff` container with Node.js, Chromium, a fixed set of fonts and
Eaglediff.

Everyone on the team captures screenshots with the same operating system,
fonts and browser, so references taken by one developer should compare cleanly
on another developer's machine. See [Limitations](#limitations) for the
Chromium version.

## Installation

```bash
ddev add-on get bserem/ddev-eaglediff
ddev restart
```

The first `ddev restart` builds the container image (about 1.5GB unpacked), so
it takes a few minutes.

Commit the files the add-on adds to `.ddev/`, so the rest of the team gets them.

## Usage

Commands run in `tests/eaglediff` in your project. The folder is created when
needed.

```bash
# Find up to 25 pages and create config.json
ddev eaglediff config --ref=https://www.example.com

# Save the reference screenshots
ddev eaglediff reference

# Capture the same site again and compare: this should pass
ddev eaglediff calibrate
```

Then set `testBaseURL` in `tests/eaglediff/config.json` to your DDEV site, such
as `https://my-project.ddev.site`, and compare it with the references:

```bash
ddev eaglediff test
ddev eaglediff report

# After reviewing the report, accept the changes as the new references
ddev eaglediff approve
```

`ddev eaglediff test` exits with `1` when something changed, as Eaglediff does.

All Eaglediff commands and options work the same way; see the
[Eaglediff documentation](https://github.com/GiorgosK/EagleDiff#readme).
Paths in options are relative to the test folder, inside the container.

### Reports

`ddev eaglediff report` opens the report in your browser. The `eaglediff`
container serves it at `https://<project>.ddev.site:9231/` (`:9230` over HTTP),
the link shown by `ddev describe`. That link opens the same report as
`ddev eaglediff report`.
Only the test folder's `.reg` directory is served; `config.json` and other
files are not.

```bash
ddev eaglediff report              # latest comparison
ddev eaglediff report --reference  # reference screenshots
ddev eaglediff report --all        # all saved comparisons
```

### Reaching your sites

- Your DDEV site: use its primary URL, `https://<project>.ddev.site`. The
  container trusts DDEV's local certificates.
- Public sites, such as production: any public URL works.
- Additional hostnames (`additional_hostnames`) are not reachable from the
  container yet. Use the primary URL, or `http://web` when the site answers on
  any hostname.

## Configuration

Change settings with `ddev dotenv set`, then `ddev restart`:

| Setting | Default | Purpose |
| --- | --- | --- |
| `--eaglediff-test-dir` | `tests/eaglediff` | Test folder, relative to the project root |
| `--eaglediff-version` | `0.1.1` | Eaglediff version installed from npm |

```bash
ddev dotenv set .ddev/.env.eaglediff --eaglediff-test-dir=tests/visual
ddev restart
```

Commit `.ddev/.env.eaglediff` so the whole team uses the same settings.

Shell access to the container: `ddev ssh -s eaglediff`.

## Limitations

- Each computer builds the image itself, and Chromium comes from Debian's
  security updates at build time. Two developers who built the image months
  apart can have different Chromium versions. Run `ddev eaglediff calibrate`
  after building; if it fails on unchanged pages, take new references, or
  rebuild with `ddev utility rebuild -s eaglediff`.
- Additional hostnames are not reachable from the container, see
  [Reaching your sites](#reaching-your-sites).

## Removal

```bash
ddev add-on remove eaglediff
ddev restart
```

Your test folder, configuration and references stay in place.

## Issues

- Problems with the DDEV add-on (container, `ddev eaglediff`, report links):
  [bserem/ddev-eaglediff issues](https://github.com/bserem/ddev-eaglediff/issues)
- Problems with screenshots, comparisons or configuration:
  [GiorgosK/EagleDiff issues](https://github.com/GiorgosK/EagleDiff/issues)

## Credits

[Eaglediff](https://github.com/GiorgosK/EagleDiff) is created and maintained
by Giorgos Kontopoulos ([@GiorgosK](https://github.com/GiorgosK)). All credit
for the visual regression testing goes to Giorgos and the Eaglediff project; this
add-on only packages it for DDEV.

The DDEV add-on is maintained by Bill Seremetis
([@bserem](https://github.com/bserem)).
