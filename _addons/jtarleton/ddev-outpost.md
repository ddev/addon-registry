---
title: "jtarleton/ddev-outpost"
github_url: "https://github.com/jtarleton/ddev-outpost"
description: "DDEV add-on for Outpost"
user: "jtarleton"
repo: "ddev-outpost"
repo_id: 1499929735
default_branch: "main"
tag_name: "v0.1.0"
ddev_version_constraint: ">= v1.24.0"
dependencies: []
type: "contrib"
created_at: "2026-12-16"
updated_at: "2026-12-17"
workflow_status: "success"
stars: 0
---

# ddev-outpost

DDEV add-on for [Outpost](https://github.com/jtarleton/outpost). Outpost pulls
a remote Drupal environment's database, code and files into this DDEV
project. It reads from remotes only, sanitizes production data before
anything else runs, and snapshots first so `ddev outpost undo` always
works.

## Install

    ddev add-on get jtarleton/ddev-outpost
    ddev restart

This installs:

- `outpostd`, downloaded from the Outpost GitHub release for your
  architecture and checksum-verified, into `.ddev/outpost/bin/`.
- The `ddev outpost …` command.
- A supervised daemon (`web_extra_daemons`) serving the API at
  `https://<project>.ddev.site:8766`. It idles until `.outpost.yml` exists.
- A read-only mount of the host's `~/.aws`.
- `outpost` on the web container's PATH, so inside `ddev ssh` you can run
  `outpost status` without the `ddev` prefix.

To use a local build before a release exists:

    GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -o /tmp/outpostd ./cmd/outpostd   # in the outpost repo
    OUTPOST_BINARY=/tmp/outpostd ddev add-on get jtarleton/ddev-outpost

## Credentials

Credentials stay on the host. Outpost picks an AWS profile by name and never
reads keys from config. Name the profile in `.outpost.yml`
(`defaults.aws.profile: outpost`, or per source), or set `AWS_PROFILE`:

    aws configure sso --profile outpost      # or: aws configure --profile outpost
    echo 'AWS_PROFILE=outpost' >> .ddev/.env # only if .outpost.yml doesn't name it
    echo 'GITHUB_TOKEN=…' >> .ddev/.env      # for the GitHub Deployments version probe
    ddev restart

Check the profile on the host first: `aws sts get-caller-identity --profile
outpost`. Changes to `~/.aws` (new keys, `aws sso login`) are picked up
without a restart: outpostd reloads the profile when credentials fail.

The profile needs nothing beyond this minimal IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::BUCKET",
      "Condition": { "StringLike": { "s3:prefix": ["prod/db/*", "stage/db/*", "prod/files/*"] } } },
    { "Effect": "Allow", "Action": "s3:GetObject",
      "Resource": ["arn:aws:s3:::BUCKET/prod/db/*", "arn:aws:s3:::BUCKET/stage/db/*", "arn:aws:s3:::BUCKET/prod/files/*"] }
  ]
}
```

A code pull over SSH needs `ddev auth ssh`.

## Use

    ddev outpost status
    ddev outpost sources
    ddev outpost pull --from prod --db                 # snapshot → import → sanitize → drush deploy
    ddev outpost pull --from prod --db --mode match    # plus the commit live when the backup was taken
    ddev outpost pull --from prod --files
    ddev outpost undo                                  # restore the pre-pull snapshot
    ddev outpost undo --code

### Dashboard

The optional [Outpost module](https://www.drupal.org/project/outpost) adds a
drag-and-drop dashboard at `/admin/outpost`, with a live log streamed from
outpostd on port 8766:

    ddev composer require --dev drupal/outpost
    ddev drush pm:install outpost

## Database server

Dumps from MySQL 8 (Aurora, for example) use `utf8mb4_0900_ai_ci`, which
older MariaDB servers can't import. Outpost checks the collation against your
local server before dropping anything, and refuses if the import would fail.
To match a MySQL 8 remote, recreate the project DB as MySQL 8.0. This destroys
the local DB:

    ddev delete -O && ddev config --database=mysql:8.0 && ddev start

## Remove

    ddev add-on remove outpost

This removes the binary and generated files. `.ddev/outpost/` keeps the
state DB and snapshots; delete it yourself if you want them gone.

## Tests

`tests/test.bats` installs the add-on into a throwaway Drupal 11 project and
checks the daemon through the router (401 without the secret, 200 with it),
the secret's permissions, and that removal keeps state. CI runs it on amd64
and arm64 against DDEV stable and HEAD, on every PR and nightly.

## License

Apache License 2.0; see [LICENSE](https://github.com/jtarleton/ddev-outpost/blob/main/LICENSE). The Drupal dashboard module,
[Outpost](https://www.drupal.org/project/outpost), is GPL-2.0-or-later.
