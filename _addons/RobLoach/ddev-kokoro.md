---
title: "RobLoach/ddev-kokoro"
github_url: "https://github.com/RobLoach/ddev-kokoro"
description: "Text-to-Speech server for DDEV."
user: "RobLoach"
repo: "ddev-kokoro"
repo_id: 1496736775
default_branch: "main"
tag_name: "v0.1.0"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-12-14"
updated_at: "2026-12-18"
workflow_status: "unknown"
stars: 1
---

[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![last commit](https://img.shields.io/github/last-commit/RobLoach/ddev-kokoro)](https://github.com/RobLoach/ddev-kokoro/commits)
[![release](https://img.shields.io/github/v/release/RobLoach/ddev-kokoro)](https://github.com/RobLoach/ddev-kokoro/releases/latest)

# DDEV Kokoro

## Overview

This add-on integrates [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI), a text-to-speech server for the [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) model, into your [DDEV](https://ddev.com/) project. It provides an OpenAI-compatible speech API and a web interface for generating audio.

[![Screenshot of Kokoro running in DDEV](https://raw.githubusercontent.com/RobLoach/ddev-kokoro/main/assets/screenshot.png)](https://github.com/RobLoach/ddev-kokoro/discussions/1)

> [*"Hello, from DDEV!"*](https://github.com/RobLoach/ddev-kokoro/discussions/1)

## Features

- **Web interface**: generate and play speech in the browser with `ddev kokoro`
- **OpenAI-compatible API**: works with any OpenAI client at `http://kokoro:8880/v1`
- **Offline**: the Kokoro-82M model comes with the image, so nothing downloads
- **Privacy**: all the voice generation work is done locally
- **Health check**: `ddev start` waits until Kokoro is ready to take requests
- **Configurable**: change the image, ports and Kokoro settings in `.ddev/.env.kokoro`

## Installation

```bash
ddev add-on get robloach/ddev-kokoro
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev kokoro` | Open the Kokoro web interface in your browser |
| `ddev kokoro docs` | Open the API documentation in your browser |
| `ddev kokoro speak "Hello World!"` | Speak text through your speakers |
| `ddev kokoro help` | Show usage and options for `ddev kokoro` |
| `ddev describe` | View service status and used ports for Kokoro |
| `ddev logs -s kokoro` | Check Kokoro logs |
| `ddev ssh -s kokoro` | Open a shell in the Kokoro container |

### Speak

`ddev kokoro speak` sends text to Kokoro and plays the result on your computer:

```bash
ddev kokoro speak "Hello World!"
ddev kokoro speak --voice=bf_emma --speed=1.2 "Cheerio!"
echo "Text from another command." | ddev kokoro speak
ddev kokoro speak --output=hello.wav "Save this instead of playing it."
```

| Option | Description |
| ------ | ----------- |
| `--voice=NAME` | Voice to use, defaults to `KOKORO_DEFAULT_VOICE` |
| `--speed=N` | Speaking speed, `1.0` is normal |
| `--output=FILE` | Save the WAV file instead of playing it |

### Endpoints

| Where | URL |
| ----- | --- |
| Web interface | `https://<project>.ddev.site:8881/web/` |
| API documentation | `https://<project>.ddev.site:8881/docs` |
| API from the host | `https://<project>.ddev.site:8881/v1` |
| API from the `web` container | `http://kokoro:8880/v1` |

### API

Any OpenAI-compatible client works by pointing its base URL at `http://kokoro:8880/v1`. The `web` container has this URL in the `KOKORO_BASE_URL` environment variable. Here's an example of using `curl` within DDEV to generate speech using the API:

```bash
ddev exec "curl -s http://kokoro:8880/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{\"model\":\"kokoro\",\"input\":\"Hello from D Dev!\",\"voice\":\"af_heart\"}' \
  -o hello.mp3"
```

See the [Kokoro-FastAPI documentation](https://github.com/remsky/Kokoro-FastAPI) for voices, voice mixing, streaming, and other options.

## Configuration

While the defaults should work in most cases, it is possible to change the behavior in `.ddev/.env.kokoro`:

```bash
# Kokoro Addon Settings. Uncomment to change, then run `ddev restart`.
# See https://github.com/RobLoach/ddev-kokoro#configuration

# Voice used when a request doesn't provide one.
#KOKORO_DEFAULT_VOICE=af_heart

# Language code to force for every voice, instead of taking it from the voice name's first letter.
#KOKORO_DEFAULT_VOICE_CODE=

# Port for the web interface and API over HTTP
#KOKORO_HTTP_PORT=8880

# Port for the web interface and API over HTTPS
#KOKORO_HTTPS_PORT=8881

# Docker image to run, such as a pinned version or the GPU image
#KOKORO_DOCKER_IMAGE=ghcr.io/remsky/kokoro-fastapi-cpu:latest
```

These can also be set with `ddev dotenv set .ddev/.env.kokoro`:

```
ddev dotenv set .ddev/.env.kokoro --kokoro-default-voice=bf_emma
ddev dotenv set .ddev/.env.kokoro --kokoro-default-voice-code=b
ddev dotenv set .ddev/.env.kokoro --kokoro-http-port=9880 --kokoro-https-port=9881
ddev dotenv set .ddev/.env.kokoro --kokoro-docker-image="ghcr.io/remsky/kokoro-fastapi-cpu:v0.10.0"
ddev restart
```

### NVIDIA GPU

Kokoro runs on the CPU by default. With an NVIDIA GPU and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) installed, add a `.ddev/docker-compose.kokoro_gpu.yaml`:

```yaml
services:
  kokoro:
    image: ghcr.io/remsky/kokoro-fastapi-gpu:latest
    # image: ghcr.io/remsky/kokoro-fastapi-gpu:latest-cu128 # NVIDIA RTX 50-series
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

Afterwards, you'll have to run `ddev restart`.

## Development

To try local changes, install the add-on from your checkout into any DDEV project:

```bash
ddev add-on get /path/to/ddev-kokoro
ddev restart
```

The tests use [Bats](https://bats-core.readthedocs.io/) with the bats-assert, bats-file and bats-support libraries. Install them with:

```bash
# Ubuntu and Debian
sudo apt install bats bats-assert bats-file bats-support

# macOS
brew tap bats-core/bats-core
brew install bats-core bats-assert bats-file bats-support
```

Then run the tests from the add-on's root directory. Each test creates a DDEV project, installs the add-on, checks it, and deletes the project:

```bash
# Run every test
bats ./tests/test.bats
```

## Credits

**Contributed and maintained by [@RobLoach](https://github.com/RobLoach)**
