---
title: "codementality/ddev-assistant-opencode-2"
github_url: "https://github.com/codementality/ddev-assistant-opencode-2"
description: "Installs OpenCode v2 in the web container of a DDEV project with project-scoped configuration and credentials."
user: "codementality"
repo: "ddev-assistant-opencode-2"
repo_id: 1484573488
default_branch: "main"
tag_name: "2.0.0"
ddev_version_constraint: ">= v1.25.4"
dependencies: []
type: "contrib"
created_at: "2026-12-05"
updated_at: "2026-12-05"
workflow_status: "success"
stars: 0
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)

# DDEV Assistant OpenCode 2

Installs [OpenCode](https://opencode.ai) v2 in the web container with a
**project-scoped** configuration and credentials.

Every DDEV project gets its own OpenCode identity: its own config, its own
plugins, its own credentials and its own session history. Your personal
`~/.config/opencode` on the host is never mounted into the container.

## Installation

```bash
ddev add-on get codementality/ddev-assistant-opencode-2
ddev restart
```

After installation, commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev exec -s web opencode` | Run OpenCode (TUI) in the web container |
| `ddev exec -s web opencode run "..."` | Run OpenCode non-interactively |
| `ddev exec -s web opencode debug paths` | Show where OpenCode resolves its paths |
| `ddev opencode-auth export` | Save this project's credentials to `.opencode/auth.json` |
| `ddev opencode-auth import` | Apply `.opencode/auth.json` to this project |
| `ddev opencode-auth list` | Show the credentials OpenCode is using |

## What gets created

The add-on creates a `.opencode/` directory in your project:

```
.opencode/
├── .gitignore                  # ignores the machine-local state below
├── auth.json                   # the credentials (created by ddev opencode-auth export)
└── config/opencode/            # -> ~/.config/opencode   (config, plugins, AGENTS.md)
    ├── opencode.jsonc
    ├── AGENTS.md
    ├── skills/                 # optional: <id>/SKILL.md
    ├── agents/                 # optional: <name>.md
    ├── commands/               # optional: <name>.md
    └── plugins/                # optional: local plugins
```

The `config` directory is meant to be committed: it holds your settings,
your agents, commands, skills and plugins. `auth.json` holds secrets and is
git-ignored.

Two more directories are mounted from the project but are git-ignored:

```
.opencode/local/state/opencode/   # -> ~/.local/state/opencode  (service registration)
```

Everything else OpenCode writes at runtime lives in Docker named volumes,
per project, and never touches your Git tree:

| Volume | Container path | Contents |
| ------ | -------------- | -------- |
| `ddev-<project>_opencode-data` | `~/.local/share/opencode` | `opencode.db` (credentials, sessions), `log/`, `repos/` |
| `ddev-<project>_opencode-cache` | `~/.cache/opencode` | plugin packages (`npm/…/node_modules`), `bin/` |

## Configuration

### Choosing a model

Pick a provider and model with `/models` inside the container, or set it in
`.opencode/config/opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-5-5"
}
```

### Credentials

Credentials live in the `opencode-data` volume, in OpenCode's SQLite
database. To authenticate interactively, run this in a terminal:

```bash
ddev exec -s web opencode auth login
```

#### Keeping credentials in the project

`ddev opencode-auth export` writes the credentials to `.opencode/auth.json`,
and `ddev opencode-auth import` applies that file. That lets you keep one
credentials file per project and switch accounts by editing the file and
re-importing:

```bash
ddev opencode-auth export          # save the current credentials
$EDITOR .opencode/auth.json        # change the key, or paste another account's
ddev opencode-auth import          # apply it
```

`import` replaces the stored credentials of every integration the file
mentions, and leaves the other integrations alone.

The file holds secrets, so `.opencode/.gitignore` excludes it. It is also
written with mode `0600`.

#### Unattended use

Keep API keys out of Git in a local env file:

```bash
ddev dotenv set .ddev/.env.web.assistant-opencode-2.local --anthropic-api-key=sk-...
```

and reference it from the config:

```jsonc
{
  "providers": {
    "anthropic": { "settings": { "apiKey": "{env:ANTHROPIC_API_KEY}" } }
  }
}
```

### Agent instructions

The add-on seeds `.opencode/config/opencode/AGENTS.md`, which OpenCode loads
as the global instruction file before any `AGENTS.md` in the working
directory. Edit it to record project conventions for your agent.

## Skills, tools and plugins

The add-on already mounts `.opencode/config/opencode/` at
`~/.config/opencode` in the web container. Put files there on the host and
OpenCode sees them. No extra mount or rebuild is needed.

### Skills

Create `.opencode/config/opencode/skills/<id>/SKILL.md`:

```markdown
---
name: Git Release
description: Prepare release notes, version bumps, and GitHub releases
---

1. Read `references/release-policy.md`.
2. Propose the version bump before changing files.
```

The directory name is the skill ID; keep supporting files beside `SKILL.md`.
OpenCode also reads `.claude/skills` and `.agents/skills` if you use them.

### Tools

MCP servers add tools. Configure them in
`.opencode/config/opencode/opencode.jsonc`:

```jsonc
{
  "mcp": {
    "servers": {
      "context7": { "type": "remote", "url": "https://mcp.context7.com/mcp" },
      "everything": {
        "type": "local",
        "command": ["npx", "-y", "@modelcontextprotocol/server-everything"]
      }
    }
  }
}
```

A `local` server runs inside the container, so its command must be installed
there. The image includes `node`/`npm`/`npx`, `python3`, `bun`/`bunx`, and
`uv`/`uvx`, so npm-, Python-, and Bun-based servers work without extra setup.
A `remote` server needs only a URL. Use `{env:NAME}` for secrets.

### Plugins

```bash
ddev exec -s web opencode plugin add opencode-example-plugin
```

The package is recorded in `.opencode/config/opencode/opencode.jsonc` and
installed into the cache volume. Plugins can add tools, commands and agents.

A local plugin placed in `.opencode/config/opencode/plugins/` loads
automatically; it can also be listed in the `plugins` array.

### Agents and commands

- Agents: `.opencode/config/opencode/agents/<name>.md`
- Commands: `.opencode/config/opencode/commands/<name>.md`

## Notes

- The OpenCode version is pinned in the web image so builds are reproducible.
  The image's `opencode` binary does not update itself; `"update": "disable"`
  in the seeded config turns off the runtime update check as well.
- OpenCode v2 has its own installer at `https://opencode.ai/v2/install`; the
  v1 installer refuses to install 2.x releases.
- The container's `HOME` is `/home/<ddev-user>`, which is why the mounts use
  `${DDEV_USER}` and not `${HOME}`: on macOS the host `HOME` is
  `/Users/<user>`, which is not where the container's OpenCode looks.
- `ddev add-on remove assistant-opencode-2` removes the generated files and
  the empty directories, and leaves your config and credentials in place.
