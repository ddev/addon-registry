---
title: "Lifnaio/ddev-lifna"
github_url: "https://github.com/Lifnaio/ddev-lifna"
description: ""
user: "Lifnaio"
repo: "ddev-lifna"
repo_id: 1266494277
default_branch: "main"
tag_name: "v0.1.12"
ddev_version_constraint: ">= v1.24.0"
dependencies: []
type: "contrib"
created_at: "2026-06-11"
updated_at: "2026-12-30"
workflow_status: "success"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![CI](https://github.com/Lifnaio/ddev-lifna/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Lifnaio/ddev-lifna/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/Lifnaio/ddev-lifna)](https://github.com/Lifnaio/ddev-lifna/commits)
[![release](https://img.shields.io/github/v/release/Lifnaio/ddev-lifna)](https://github.com/Lifnaio/ddev-lifna/releases/latest)

# DDEV Lifna

Connect an existing DDEV Drupal project to a Lifna-hosted environment.

This add-on installs a native DDEV provider named `lifna`, so existing projects can use:

```bash
ddev pull lifna
ddev push lifna
ddev lifna status
ddev lifna spinup
ddev lifna pause
```

Code remains Git-first. The provider only syncs the database and Drupal public files, matching DDEV hosting-provider conventions.

## Install

Requires DDEV v1.24.0+ and an existing DDEV Drupal project.

From a DDEV project root:

```bash
ddev add-on get Lifnaio/ddev-lifna
ddev restart
```

To test a local checkout while developing this add-on, use the same command with a local path, for example `ddev add-on get /path/to/ddev-lifna`.

## Upgrade

Repeat the install command to update to the latest release:

```bash
ddev add-on get Lifnaio/ddev-lifna
ddev restart
```

If the project came from an older Lifna local dev kit, DDEV reports that it won't overwrite some files. Delete `.ddev/providers/lifna.yaml`, `.ddev/commands/host/lifna` and `.ddev/lifna/client.sh`, install the add-on again and reconnect the project.

Check the installed version with `ddev add-on list --installed`.

## Connect A Project

In Lifna, open the site, then **Data and local development**. The direct URL is:

```text
https://cloud.lifna.io/sites/<site-slug>/export?tab=ddev
```

Choose the environment, create a token and copy it. It can pull. Turn on **Push** or **Start and pause** only if you need them; you can change that later without a new token.

Then run:

```bash
ddev lifna connect \
  --site=my-site \
  --environment=main
```

Paste the token when prompted. The command then asks Lifna to check it, and says **Connected** only when Lifna accepts it. If the project isn't running yet, start it and run `ddev lifna status`.

For local Lifna platform development only, set `LIFNA_DEV_MODE=1` or pass `--dev` with `--base-url` when connecting to a local HTTPS or localhost URL.

The command writes:

- `.lifna/environment.json` with the Lifna site/environment link.
- `.ddev/lifna/.env` with the local token.

Both are ignored locally by generated `.gitignore` files.

## Daily Workflow

```bash
ddev lifna status
ddev pull lifna
ddev push lifna
ddev lifna pause
ddev lifna spinup
ddev lifna open
```

`ddev pull lifna` downloads the Lifna database and public files into the DDEV project.

`ddev push lifna` sends the local database and public files to the connected Lifna environment. It replaces what is there. Lifna:

1. takes a backup of the environment,
2. checks the upload before it changes anything,
3. imports it and checks that Drupal starts,
4. puts the backup back if any of that fails.

If the connection drops, run the command again. An upload of unchanged data carries on where it stopped.

Lifna tells the add-on which environments are production, whatever they are called. Production refuses uploads until the site's owner allows them for an hour under **Data and local development**. A push or a pause then does nothing until you name the environment:

```bash
ddev push lifna --environment=LIFNA_CONFIRM_PUSH=my-site/main
ddev lifna pause my-site/main
```

A database pulled from production has personal data removed before it leaves Lifna: email addresses, passwords, sessions, logs and form submissions. Sign in to your local copy with `ddev drush uli`. Uploaded public files are copied as they are. Don't push that copy back to production: it would replace the real email addresses and passwords.

Environments that don't run on a Lifna Pod, such as those on a self-hosted Lifna, use an older way of copying. There, a pulled database is **not** anonymised, so handle it as personal data. A push takes a backup first and puts it back if the import fails, as long as that Lifna is up to date. An older one takes no backup, and the add-on says so before you push to production.

## What Has Been Tested

Automated tests cover:

- Add-on installation into a disposable DDEV Drupal project.
- Generated DDEV provider and host command files.
- Scoped token storage without command-line token input.
- Production base URL protection and explicit local development mode.
- Connecting only when Lifna accepts the token.
- Token-safe diagnostics.
- Production push and pause confirmation.
- Pulled files landing in the project's files directory.
- Failed, truncated and damaged downloads.
- Uploads in parts, interrupted uploads, failed imports, and links that never see the Lifna token.
- Files archive traversal protection before extraction.

## Limitations

- Database and public files are synced; code stays Git-first.
- Lifna API endpoints and token generation must be available in the Lifna app before pull, push, and lifecycle commands can complete.
- Local development URLs require explicit `--dev` or `LIFNA_DEV_MODE=1`.

## Security Model

The add-on uses a Lifna local access token created in the Lifna UI. Each token is scoped to one site and environment, and always carries limited actions plus an expiry date. Lifna still checks your account permissions for the requested site on every API call.

Tokens are read from the secure prompt during `ddev lifna connect` or from `LIFNA_TOKEN`. Do not pass tokens as command-line arguments and do not commit `.ddev/lifna/.env`.

Production connections default to `https://cloud.lifna.io` unless explicit dev mode is enabled.

## Testing

The test suite is written with Bats and includes shell-level security tests plus a DDEV install smoke test.

```bash
bash -n commands/host/lifna lifna/client.sh
shellcheck commands/host/lifna lifna/client.sh
yamllint .
bats tests
```

GitHub Actions runs the same lint checks and uses DDEV's add-on test action to install the add-on into a disposable DDEV project.

## Publish

The recommended GitHub repo name is `ddev-lifna`, with the `ddev-get` topic added for DDEV add-on discovery.
