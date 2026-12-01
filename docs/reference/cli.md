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
| `-o`, `--output`, `--html FILE` | `reports/<package>_vulnerability_report.html` | where to write the report; with `--json` and no `-o`, none is written |
| `--json FILE` | | write the findings as JSON, `-` for stdout ([JSON output](#json-output)) |
| `-q`, `--quiet` | off | print nothing to stdout; warnings and errors still go to stderr |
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
| `--no-color` | accepted for parity with the other Full-Stack-Spectrum tools; Vulnly's output has no colour |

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
| `1` | a `--fail-on` category occurred, or couldn't be checked |
| `2` | the input couldn't be read or understood, or bad command-line usage |

## JSON output

`--json FILE` writes the findings as data, for scripts, dashboards and editors; `--json -` writes it to stdout and nothing else. On its own it replaces the HTML report; add `-o` (or `--html`) for both.

```console
$ vulnly scan.json --json - | jq '.summary'
{
  "total": 3, "critical": 1, "high": 0, "medium": 1, "low": 1, "unknown": 0,
  "fixable": 1, "known_exploited": 0, "likely_exploited": 1, "vex_ruled_out": 0
}
```

| Key | |
| --- | --- |
| `tool` | `{"name": "vulnly", "version": …}` |
| `schema_version` | `1`; it goes up only if a key is renamed or removed |
| `report` | `scan`, or `repository` for a Cloudsmith repository summary (which has `summary` and `packages` instead of the keys below) |
| `source`, `scanner` | the input format (`trivy`, `grype`, `snyk`, `cloudsmith`, `cloudsmith-osv`) and its display name |
| `target` | `repository`, `package_name`, `package_version`, `package_format`, `scan_target`, `scan_id`, `scan_date` |
| `summary` | counts by severity, `fixable`, `known_exploited`, `likely_exploited` and `vex_ruled_out`. The exploited counts are `null` when that data wasn't looked up, so "none" and "not checked" differ. |
| `enrichment` | whether KEV and EPSS were checked, their versions, the EPSS threshold, and any notes |
| `vulnerabilities` | every finding, in the report's order (`--sort`) |
| `vex_ruled_out` | findings VEX marked `not_affected` or `fixed`, with `vex_status` and `vex_justification` |
| `fail_on` | the `--fail-on` `categories`, those `triggered` with their counts, and those `unchecked` |

Each finding has `identifier`, `aliases`, `package`, `affected_version`, `fixed_version` (`null` without a fix), `fixable`, `title`, `severity` (one of the five levels the report uses), `cvss` (a number or `null`), `kev` (`date_added`, `due_date`, `ransomware`, or `null`), `epss` and `epss_percentile` (or `null`), and `priority`: `known_exploited`, `likely_exploited` or `other`. Findings VEX left under investigation also have `vex_status`.

## Terminal output

```console
$ vulnly scan.json
Report generated: reports/…_vulnerability_report.html (3 vulnerabilities)
  CRITICAL: 1  MEDIUM: 1  LOW: 1
  0 known exploited (KEV), 1 likely exploited (EPSS ≥ 10%)
```

The last line appears when KEV or EPSS data was looked up, and also counts findings VEX ruled out. A clean scan says `No vulnerabilities found.` With `--json` and no `-o`, the first line reads `Findings written: …` instead.
