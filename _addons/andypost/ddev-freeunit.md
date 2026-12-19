---
title: "andypost/ddev-freeunit"
github_url: "https://github.com/andypost/ddev-freeunit"
description: "FreeUnit web server for DDEV"
user: "andypost"
repo: "ddev-freeunit"
repo_id: 1498497304
default_branch: "main"
tag_name: "v0.1.0"
ddev_version_constraint: ">= v1.25.0"
dependencies: []
type: "contrib"
created_at: "2026-12-15"
updated_at: "2026-12-16"
workflow_status: "success"
stars: 2
---

# FreeUnit for DDEV

[![tests](https://github.com/andypost/ddev-freeunit/actions/workflows/tests.yml/badge.svg)](https://github.com/andypost/ddev-freeunit/actions/workflows/tests.yml)

Run your Drupal site on [FreeUnit](https://freeunit.org) in
[DDEV](https://ddev.com). FreeUnit replaces nginx and php-fpm in the web
container and runs PHP itself. Drush, Composer, Xdebug, Mailpit and the
database work as before.

## How it works

- **One server, no FastCGI.** FreeUnit serves static files and runs PHP
  in its own worker processes. There is no nginx and no php-fpm socket
  between them.
- **JSON configuration.** Listeners, routes and the PHP application are in
  one JSON file. The add-on keeps it in `.ddev/freeunit/drupal.json`.
- **Live changes.** FreeUnit applies a new configuration through its control
  API without a restart. If the configuration is not valid, FreeUnit keeps
  the old one and tells you why.

## Quick start: a new Drupal 12 site

Drupal 12 needs PHP 8.5; DDEV's `drupal12` project type sets it.

```bash
mkdir my-site && cd my-site
ddev config --project-type=drupal12 --docroot=web
ddev start
ddev composer create-project "drupal/recommended-project:^12"

ddev add-on get andypost/ddev-freeunit
ddev restart        # the first restart builds FreeUnit, about a minute
ddev launch         # the Drupal installer, served by FreeUnit
```

To check that FreeUnit answers:

```bash
curl -sI https://my-site.ddev.site | grep -i '^server'
# server: Unit/1.37.3
```

For an existing site, run only the last three commands in its project
directory.

## Commands

| Command | What it does |
| --- | --- |
| `ddev freeunit reload` | Applies `.ddev/freeunit/drupal.json` without a restart; prints FreeUnit's error if the file is invalid |
| `ddev freeunit restart` | Starts new PHP processes (clears OPcache) |
| `ddev freeunit status` | Shows connections, requests and PHP processes |
| `ddev freeunit config` | Shows the configuration that runs |
| `ddev freeunit log` | Shows the last lines of the FreeUnit log (`ddev logs` has it too) |
| `ddev xdebug on` | Works as usual; DDEV restarts FreeUnit with Xdebug loaded |

## Settings

- **PHP version.** FreeUnit uses the project's PHP. For PHP 8.6 (NTS, needs
  DDEV v1.25.6 or later): `ddev config --php-version=8.6 && ddev restart`.
  The add-on builds FreeUnit again for the new version.
- **php.ini.** FreeUnit reads the same `php.ini` and `conf.d` as php-fpm
  would, so `.ddev/php/*.ini` works. Run `ddev restart` after a change.
- **Routes.** Edit `.ddev/freeunit/drupal.json`, then
  `ddev freeunit reload`. Remove its `#ddev-generated` line first, or the
  next `ddev add-on get` replaces your changes.
- **FreeUnit version.**
  `ddev dotenv set .ddev/.env.freeunit --freeunit-version=1.37.3`, then
  `ddev restart`.

## Switch back to nginx

```bash
ddev add-on remove freeunit
ddev restart
```

## Known limits

- The first `ddev restart`, and the first one after a PHP or DDEV upgrade,
  compiles FreeUnit in the web image. It needs access to github.com.
- FreeUnit runs as your user, as php-fpm does in DDEV. The `user`, `group`
  and `isolation` application options do not apply.
- The routes are written for Drupal 10 and later. Other applications need
  their own routes in `drupal.json`.
- DDEV publishes no direct host port for FreeUnit; use the project URL.

## Learn more

- [FreeUnit documentation](https://docs.freeunit.org/)
- [PHP applications](https://docs.freeunit.org/configuration/#configuration-php)
  and [PHP options](https://docs.freeunit.org/configuration/#configuration-php-options),
  for example `php.ini` values for one application
- [Routes](https://docs.freeunit.org/configuration/#configuration-routes)
  and [static files](https://docs.freeunit.org/configuration/#configuration-static),
  to change `drupal.json`
- [Drupal on FreeUnit](https://docs.freeunit.org/howto/drupal/), the
  FreeUnit recipe for Drupal
- [PHP OPcache](https://docs.freeunit.org/howto/php-opcache/) and the
  [control API](https://docs.freeunit.org/controlapi/), used by
  `ddev freeunit restart` and `ddev freeunit reload`
- [Troubleshooting](https://docs.freeunit.org/troubleshooting/)

## Tests

`tests/test.bats` follows the
[DDEV add-on template](https://github.com/ddev/ddev-addon-template). It
needs DDEV, Docker and bats:

```bash
bats ./tests/test.bats
```
