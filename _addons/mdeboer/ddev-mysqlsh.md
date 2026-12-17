---
title: "mdeboer/ddev-mysqlsh"
github_url: "https://github.com/mdeboer/ddev-mysqlsh"
description: "DDEV addon to provide MySQL Shell"
user: "mdeboer"
repo: "ddev-mysqlsh"
repo_id: 1496808214
default_branch: "main"
tag_name: "v1.0.0"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-12-14"
updated_at: "2026-12-14"
workflow_status: "success"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/mdeboer/ddev-mysqlsh/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/mdeboer/ddev-mysqlsh/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/mdeboer/ddev-mysqlsh)](https://github.com/mdeboer/ddev-mysqlsh/commits)
[![release](https://img.shields.io/github/v/release/mdeboer/ddev-mysqlsh)](https://github.com/mdeboer/ddev-mysqlsh/releases/latest)

# DDEV MySQL Shell

## Overview

This add-on installs [MySQL Shell](https://dev.mysql.com/doc/mysql-shell/en/) (`mysqlsh`) 26.7 or newer in the db container of your [DDEV](https://ddev.com/) project, and adds commands to open it and to export and import databases with its fast, parallel dump utilities.

It needs MySQL 8.4 or newer (`database: type: mysql`, `version: "8.4"`). Installing it on a MariaDB, PostgreSQL or older MySQL project is refused. If you change the database type later, the db image still builds, but MySQL Shell isn't installed and the commands say so.

MySQL Shell comes from Percona's package repository and adds about 800 MB to the db image.

## Installation

```bash
ddev add-on get mdeboer/ddev-mysqlsh
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

### `ddev mysqlsh`

Runs MySQL Shell in the db container.

Without arguments, it opens an SQL session on the project database (`db`) as `root`, like `ddev mysql`:

```bash
ddev mysqlsh
echo 'SHOW TABLES;' | ddev mysqlsh
```

With arguments, they are passed to `mysqlsh` unchanged, so you choose the connection and mode yourself. The server listens on `127.0.0.1:3306`; the users are `root`/`root` and `db`/`db`:

```bash
ddev mysqlsh --uri=root:root@127.0.0.1:3306 --js
```

### `ddev mysqlsh-export`

Dumps a database with MySQL Shell's parallel `util.dumpSchemas` and writes it as one archive file, anywhere on your computer.

```bash
ddev mysqlsh-export [path] [--database=NAME] [--threads=N] [--force]
```

| Option            | Default                                                   |
|-------------------|-----------------------------------------------------------|
| `path`            | `<database>-<YYYYmmddHHMM>.mysqlsh.tar` in your current directory; a directory gets that file name inside it; relative paths start from your current directory |
| `--database=NAME` | `db`                                                      |
| `--threads=N`     | the number of CPUs in the db container                    |
| `--force`         | off: an existing file is never overwritten without it     |

```bash
ddev mysqlsh-export ~/dumps/site.tar --threads=4
```

The archive is an uncompressed `tar` of a MySQL Shell dump directory. The data chunks inside it are already compressed with zstd, so there's no point compressing the archive again. While it runs, the dump is staged in `.ddev/.importdb-mysqlsh/`, so an export needs free disk space of about twice the dump size. That folder is git-ignored, skipped by Mutagen, and cleaned up afterwards, also when the export fails or is interrupted. Only a hard kill or a crash can leave a `run.*` folder behind there; `ddev add-on remove mysqlsh` removes it, or you can delete it yourself.

### `ddev mysqlsh-import`

Loads a MySQL Shell dump with the parallel `util.loadDump`.

```bash
ddev mysqlsh-import <path> [--database=NAME] [--threads=N] [--buffer-size=SIZE] [--no-drop]
```

`path` can be:

- an archive made by `ddev mysqlsh-export`, or any `tar` with a MySQL Shell dump at its top level or one directory down;
- a plain MySQL Shell dump directory, for example one made by `util.dumpSchemas` elsewhere.

Only single-schema dumps are supported. A dump with several schemas (or a `util.dumpInstance` dump of several schemas) is refused before anything changes. The schema is loaded under the name given with `--database`, whatever it was called where the dump was made. Views, routines and triggers that name the original schema explicitly keep pointing at it, so a dump with those loads best into a database of the same name.

| Option            | Default                                                                                  |
|-------------------|------------------------------------------------------------------------------------------|
| `--database=NAME` | `db`; a database that doesn't exist yet is created, and the `db` user gets access to it  |
| `--threads=N`     | the number of CPUs in the db container; also used for `innodb_ddl_threads` (at most 64)  |
| `--buffer-size=SIZE` | `256M`: `innodb_ddl_buffer_size`, the sort buffer per index build (`64K` to just under `4G`) |
| `--no-drop`       | off: the database is dropped first, like `ddev import-db` does                           |

For speed, the import creates secondary indexes after loading the data (`deferTableIndexes: 'all'`) and raises `innodb_ddl_threads` and `innodb_ddl_buffer_size` for the duration of the import. Both are put back to their previous values afterwards, also when the import fails. Several indexes are built at once, each with its own buffer, so a large import can briefly use a few GB of memory; lower `--buffer-size` (e.g. `64M`) on a machine with little memory.

MySQL Shell may report warnings such as `Data truncated for column ...` for rows that contain invalid values, for example an empty string in an `ENUM` column. These are warnings, not failures: the rows are loaded with the same values as in the source.

Before anything is dropped, the import checks that the dump is complete and that MySQL Shell can load it (a dry run of `util.loadDump`), so a dump that can't be loaded leaves your database untouched. If the load itself fails after the drop, the database is left empty or incomplete and the import says so; fix the cause and import again. The import stages the dump in `.ddev/.importdb-mysqlsh/` as well, so it needs free disk space for that copy on top of the database itself.

With `--no-drop`, the dump is loaded into the existing database. If that database already has any of the dump's tables, the import fails with MySQL Shell's "duplicate objects" error and nothing is changed.

```bash
ddev mysqlsh-import ~/dumps/site.tar
ddev mysqlsh-import ~/dumps/site --database=other
```

## Credits

**Contributed and maintained by [@mdeboer](https://github.com/mdeboer)**
