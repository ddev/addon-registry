---
title: "iswilson/ddev-civicrm-contrib"
github_url: "https://github.com/iswilson/ddev-civicrm-contrib"
description: "DDEV add-on for developing a CiviCRM extension from its own repo (instead of nested inside a CiviCRM install)."
user: "iswilson"
repo: "ddev-civicrm-contrib"
repo_id: 1510481905
default_branch: "main"
tag_name: "v0.2.2"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-12-24"
updated_at: "2026-12-30"
workflow_status: "success"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/iswilson/ddev-civicrm-contrib/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/iswilson/ddev-civicrm-contrib/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/iswilson/ddev-civicrm-contrib)](https://github.com/iswilson/ddev-civicrm-contrib/commits)
[![release](https://img.shields.io/github/v/release/iswilson/ddev-civicrm-contrib)](https://github.com/iswilson/ddev-civicrm-contrib/releases/latest)

# DDEV CiviCRM Contrib

## Overview

[DDEV] add-on for developing a CiviCRM extension from its own repo (instead of nested inside a CiviCRM install).

Installs CiviCRM Standalone into your extension's repo (e.g. `web/`) and symlinks the extension into it (e.g. `web/ext/`).

Provides DDEV commands for code quality + tests (including some of the same checks run by CiviCRM's CI), so you can fix issues before you push.

## Installation

From your extension's root folder:

```bash
ddev config --project-type=php --docroot=web
ddev add-on get iswilson/ddev-civicrm-contrib
ddev restart
ddev civi-setup  # Prints a login link at the end.
ddev cv ext:enable <extension-name>
```

## Commands

| Command | Description |
| - | - |
| `ddev civi-setup` | Install CiviCRM Standalone + devtools + symlink the extension |
| `ddev civi-setup --reinstall` | Delete the docroot and databases (db, test), then install again |
| `ddev civi-symlink` | Symlink this extension into the CiviCRM site (run again after adding files/folders to extension root) |
| `ddev civilint` | Check the style of uncommitted changes with [civilint] |
| `ddev civilint --fix` | Fix style problems (that can be fixed) automatically |
| `ddev civistrings` | Run [civistrings], the string extractor for CiviCRM extensions |
| `ddev civix` | Run [civix], the CiviCRM extension CLI |
| `ddev coworker` | Run [coworker] to execute CiviCRM background jobs |
| `ddev cv` | Run [cv], the CiviCRM CLI utility |
| `ddev phpcompatibility` | Check this extension for [PHPCompatibility] problems |
| `ddev phpstan` | Run [PHPStan], the PHP static analysis tool |
| `ddev phpunit` | Run this extension's [PHPUnit] tests |

## Usage

### Add extensions yours depends on

Use `cv` to download and enable them:
```bash
ddev cv ext:download org.example.foobar
```

### Start a new extension
```bash
# Set up project folder.
git init my_extension && cd my_extension
ddev config --project-type=php --docroot=web
ddev add-on get iswilson/ddev-civicrm-contrib
ddev restart
ddev civi-setup

# Generate extension skeleton with civix.
ddev civix generate:module my_extension --author="Your Name" --email="you@example.com" --enable=no
cp -r my_extension/. . && rm -r my_extension

# Symlink and enable it.
ddev civi-symlink
ddev cv ext:enable my_extension
```

### civi-setup

The initial login link will expire after 5 minutes. Get a new one with:
```bash
ddev cv url civicrm/dashboard -LU admin --out=list
```

Change the CiviCRM version using this environment variable (defaults to stable):
```bash
ddev config --web-environment-add="CIVICRM_VERSION=6.21.3"
ddev restart
ddev civi-setup --reinstall
```

Update dev tools:
```bash
ddev exec composer update --working-dir=.ddev/civicrm
```

### civi-symlink

This should be run every time you add a new file or folder to the root of your extension folder:
```bash
ddev civi-symlink
```

### civilint

By default `civilint` only checks uncommitted changes. To check the whole extension:
```bash
git ls-files | grep -Ev '^(vendor|node_modules)/' | ddev civilint -
```

If your extension has JavaScript, add a `.jshintrc` containing `{"esversion": 11}`.

### civistrings

Scan the extension for translatable strings:
```bash
mkdir -p l10n
git ls-files | ddev civistrings -N -o l10n/my_extension.pot -
```

## Credits

**Contributed and maintained by [@iswilson](https://github.com/iswilson)**

Inspired by [ddev-drupal-contrib]

[DDEV]: https://ddev.com
[ddev-drupal-contrib]: https://github.com/ddev/ddev-drupal-contrib
[civilint]: https://github.com/civicrm/civicrm-buildkit/tree/master/tools/civilint
[civistrings]: https://github.com/civicrm/civistrings
[civix]: https://github.com/totten/civix
[coworker]: https://lab.civicrm.org/dev/coworker
[cv]: https://github.com/civicrm/cv
[PHPCompatibility]: https://github.com/PHPCompatibility/PHPCompatibility
[PHPStan]: https://phpstan.org
[PHPUnit]: https://phpunit.de
