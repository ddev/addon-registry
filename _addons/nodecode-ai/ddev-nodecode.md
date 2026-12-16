---
title: "nodecode-ai/ddev-nodecode"
github_url: "https://github.com/nodecode-ai/ddev-nodecode"
description: "DDEV add-on: Nodecode CLI in the web container"
user: "nodecode-ai"
repo: "ddev-nodecode"
repo_id: 1497882200
default_branch: "main"
tag_name: ""
ddev_version_constraint: ""
dependencies: []
type: "contrib"
created_at: "2026-12-15"
updated_at: "2026-12-15"
workflow_status: "unknown"
stars: 0
---

# ddev-nodecode

A DDEV add-on that puts the [Nodecode](https://nodecode.ai) CLI in the web container.

## Installation

```bash
ddev add-on get nodecode-ai/ddev-nodecode
ddev restart
```

## Usage

```bash
ddev nodecode --version
```

The first run installs Nodecode with `curl -fsSL https://nodecode.ai/install.sh | sh`.

Nodecode is an open-source living agent written in Lisp that remembers your project between sessions and runs its own tools. It ships with Cyber v1, an abliterated LLM API hosted in Europe with zero data retention. https://nodecode.ai
