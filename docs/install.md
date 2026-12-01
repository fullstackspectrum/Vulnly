---
title: Install
description: Install Vulnly with pip, pipx, uvx or Homebrew.
---

# Install

Vulnly is one Python package with no runtime dependencies. It needs Python 3.10 or later.

## pip or pipx

```bash
pip install vulnly
# or
pipx install vulnly
```

## uvx

Run it without installing, for example in CI:

```bash
uvx vulnly scan.json
```

## Homebrew

On macOS and Linux:

```bash
brew install fullstackspectrum/vulnly/vulnly
```

## Check it works

```console
$ vulnly --version
vulnly 1.3.1
```

## Update checks

When run in a terminal, Vulnly checks PyPI for a newer version and says so. The check is skipped when stderr isn't a terminal, so it never runs in CI or when output is piped. Set `VULNLY_NO_UPDATE_CHECK=1` to turn it off everywhere.
