---
title: CLI flags
description: Every vulnly option, with defaults, and its environment variables.
---

# CLI flags

```text
vulnly INPUT [options]
```

`INPUT` is a JSON file, or `-` to read from stdin.

## Report

| Flag | Default | |
| --- | --- | --- |
| `-o`, `--output FILE` | `reports/<package>_vulnerability_report.html` | where to write the report |
| `--source SOURCE` | detected | `trivy`, `grype`, `snyk`, `cloudsmith` or `cloudsmith-osv` ([Scanners](../guides/scanners.md)) |
| `--theme THEME` | `dark` | the theme the report opens in: `dark` or `light` |
| `--logo FILE` | Vulnly logo | your own logo, embedded ([Logo and theme](../guides/branding.md)) |
| `--package NAME` | from the input | package name in the report header |
| `--package-version VERSION` | from the input | package version in the report header |
| `--repository PATH` | from the input | repository path in the report header |

## Prioritising

| Flag | Default | |
| --- | --- | --- |
| `--no-enrich` | off | don't look up KEV or EPSS (or set `VULNLY_NO_ENRICH=1`) |
| `--kev FILE` | fetched | use a downloaded KEV catalogue (CISA's JSON) |
| `--epss FILE` | fetched | use a downloaded EPSS file (FIRST's daily CSV, plain or `.gz`) |
| `--epss-threshold P` | `0.1` | EPSS score that counts as likely exploited (10%) |
| `--sort ORDER` | `priority` | `priority` (known exploited, likely exploited, then severity) or `severity` |
| `--vex FILE` | | apply an OpenVEX document (repeatable; [VEX](../guides/vex.md)) |
| `--fail-on LIST` | | exit `1` if any of `kev`, `epss`, `critical`, `high`, `fixable` occur ([Fail a build](../guides/ci-gating.md)) |

## Other

| Flag | |
| --- | --- |
| `-h`, `--help` | show help and exit |
| `-v`, `--version` | print the version and exit |

## Environment

| Variable | |
| --- | --- |
| `VULNLY_NO_ENRICH` | any value skips the KEV and EPSS lookups, like `--no-enrich` |
| `VULNLY_NO_UPDATE_CHECK` | any value skips the PyPI version check |
| `VULNLY_CACHE_DIR` | where lookups are cached, instead of `~/.cache/vulnly` |
| `XDG_CACHE_HOME` | used as `$XDG_CACHE_HOME/vulnly` when set |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | report written, and nothing in `--fail-on` occurred |
| `1` | a `--fail-on` category occurred, or the input couldn't be read or understood |
| `2` | bad command-line usage |

## Terminal output

```console
$ vulnly scan.json
Report generated: reports/…_vulnerability_report.html (3 vulnerabilities)
  CRITICAL: 1  MEDIUM: 1  LOW: 1
  0 known exploited (KEV), 1 likely exploited (EPSS ≥ 10%)
```

The last line appears when KEV or EPSS data was looked up, and also counts findings VEX ruled out. A clean scan says `No vulnerabilities found.`
