---
title: "vlaaibaar/ddev-addon"
github_url: "https://github.com/vlaaibaar/ddev-addon"
description: "Shared DDEV add-on for Vlaaibaar projects"
user: "vlaaibaar"
repo: "ddev-addon"
repo_id: 1462461683
default_branch: "main"
tag_name: "v1.3.0"
ddev_version_constraint: ">= v1.24.0"
dependencies: []
type: "contrib"
created_at: "2026-11-18"
updated_at: "2026-12-14"
workflow_status: "unknown"
stars: 0
---

# vlaaibaar/ddev-addon

Shared DDEV features for Vlaaibaar projects. Install or update in a project with:

```
ddev add-on get vlaaibaar/ddev-addon
ddev restart
```

Updating overwrites only the add-on's own files (marked `#ddev-generated`). Project settings are never overwritten.

## Sync: pull/push database and uploads

Adds the DDEV providers `production` and `staging` for Craft CMS sites.

1. Fill in the shared settings in `.ddev/vlaaibaar/sync/production.env` and `staging.env` (created on install). Commit them.
2. Each developer syncs with their **own** SSH user, set in `production.local.env` / `staging.local.env` next to the shared files (see `example.local.env`). These files are gitignored. On Cloudways, use a personal application user with your own public key: its access ends with the person, it only reaches this application, and it runs the app's PHP version.

   A shared user (e.g. the Cloudways master user, with each developer's own key added to it) can be set as `SSH_USER` in the shared `.env` file instead; a `.local.env` value still overrides it. Use absolute paths when users have different home folders.
3. Use it:

```
ddev auth ssh                       # once per session
ddev pull production                # DB + uploads -> local
ddev pull staging --skip-files      # DB only
ddev pull staging --skip-db         # uploads only
ddev push staging                   # local DB + uploads -> staging
ddev push staging --skip-files      # DB only
ddev push staging --skip-db         # uploads only
```

Add `-y` to skip the confirmation prompt.

| Setting | Meaning |
| --- | --- |
| `SSH_HOST` | Host or IP of the server, without a user. An older `user@host` value still works |
| `SSH_USER` | Your own SSH user, in `<env>.local.env`. Optionally a shared user in `<env>.env`, which `.local.env` overrides. SSH keys handle authentication |
| `REMOTE_PATH` | Folder with the `craft` executable. Relative paths start from the SSH user's home folder, so an absolute path (e.g. `/home/<server>.cloudwaysapps.com/<app>/public_html`) works for every user |
| `REMOTE_UPLOADS` | Optional. Server folder for the first upload dir, default `REMOTE_PATH` + its path in the project (e.g. `public_html/web/uploads`). Only needed when it lives elsewhere, e.g. a shared dir with release/symlink deploys |
| `ALLOW_PUSH` | `true` allows `ddev push`. Created as `false` for production, `true` for staging |
| `REMOTE_PHP` | Optional. PHP binary on the server, default `php<version>` from `php_version` in `.ddev/config.yaml` (e.g. `php8.3`), falling back to `php` if that doesn't exist |

How it works:
- The database is exported and restored with Craft's `craft db/backup` / `db/restore` on the server, so no database passwords are needed locally. After a push, `craft up` runs. MySQL 8 collations (`utf8mb4_0900_*`) in the local schema are rewritten to `utf8mb4_unicode_ci` on push, so the dump also restores on MariaDB or MySQL 5.7.
- Commands on the server run with `umask 002`, and pushed uploads get fixed modes (directories `775`, files `664`), so they stay readable for the web server and writable for the site, whoever owns them.
- Pulling uploads mirrors the server (local-only files are removed), except a `.gitignore` or `.gitkeep` at the top of the local upload dir, which is kept. Pushing uploads never deletes files on the server.
- The folders synced are the `upload_dirs` in `.ddev/config.yaml` (relative to the docroot; `../storage/...` for a folder outside it). On the server, each one is the same path under `REMOTE_PATH`. Add a folder there to sync it, e.g.

  ```yaml
  upload_dirs:
      - uploads
      - afas-uploads
  ```

  DDEV imports pulled files into the first one only; the add-on rsyncs the others directly, with the same rules (pull mirrors and keeps a local top-level `.gitignore`/`.gitkeep`, push never deletes). `--skip-files` skips all of them. A folder missing on the server is skipped on pull and created on push.
