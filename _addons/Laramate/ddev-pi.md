---
title: "Laramate/ddev-pi"
github_url: "https://github.com/Laramate/ddev-pi"
description: "Installs pi coding agent in the web container."
user: "Laramate"
repo: "ddev-pi"
repo_id: 1487131810
default_branch: "main"
tag_name: "1.1.0"
ddev_version_constraint: ">= v1.24.3"
dependencies: []
type: "contrib"
created_at: "2026-12-07"
updated_at: "2026-12-08"
workflow_status: "unknown"
stars: 0
---

<p style="background: white; padding: 40px 20px 20px 20px; text-align: center">
<a href="https://laramate.de" target="_blank"><img src="https://laramate.de/laramate.webp" width="200" alt="Laravel Logo"></a>
</p>

# ddev-pi

DDEV add-on that installs the [pi coding agent](https://pi.dev) in the web container and adds a `ddev pi` command.

What it does:

- Installs pi and its extensions automatically after every `ddev start` / `ddev restart`, without any interactive prompts.
- Marks the project folder (`/var/www/html`) as trusted, so pi does not ask after every container restart.
- Adds `ddev pi`, which starts pi in the web container, in the folder that matches your current host folder.

## Installation

```bash
ddev add-on get laramate/ddev-pi
ddev restart
```

## Credentials

API keys and providers are not part of the add-on or the project. Each developer keeps their pi config in their **global** DDEV homeadditions on the host:

```
~/.ddev/homeadditions/.pi/agent/auth.json
~/.ddev/homeadditions/.pi/agent/models.json
```

DDEV copies `~/.ddev/homeadditions` into the home directory of every web container on start.

## Usage

```bash
ddev pi            # start pi
ddev pi --help     # arguments are passed through
```

## Configuration

Default extensions:

- `npm:pi-ask-user`
- `npm:@mjasnikovs/pi-task`

Override them per project (space-separated):

```bash
ddev config --web-environment-add="PI_PACKAGES=npm:pi-ask-user npm:@mjasnikovs/pi-task"
ddev restart
```

The installation log is written to `/tmp/pi-install.log` in the web container.

## Security note

Because the project folder is trusted automatically, pi loads project-local resources (`.pi/settings.json`, `.pi/extensions`, `.pi/skills`, `.agents/skills`, ...) without asking. Only use this add-on in repositories you trust.

## Customizing

All files carry a `#ddev-generated` marker. Remove that line from a file in your project's `.ddev` directory to keep your own version when the add-on is updated.

## Removal

```bash
ddev add-on remove pi
ddev restart
```
---
### About Laramate
We build high-performance custom software and CRM systems that adapt to you. Leveraging
the power of Laravel, React, and Statamic, we create digital experiences tailored
specifically to your operational needs.

---
&copy; 2026 Laramate
&nbsp;&bull;&nbsp; [www.laramate.de][Laramate Website]
&nbsp;&bull;&nbsp; [github.com/Laramate][Laramate Github]

<!-- Common References -->
[logo]: https://avatars1.githubusercontent.com/u/45978330?s=100
[Laramate Website]: http://www.laramate.de
[Laramate Github]: https://github.com/Laramate
