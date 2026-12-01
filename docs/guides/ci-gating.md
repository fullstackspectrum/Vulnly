---
title: Fail a build
description: Use --fail-on to fail CI on exploited, severe or fixable findings, with a GitHub Actions example.
---

# Fail a build

`--fail-on` exits with code `1` when any of the listed categories occur. The report is written either way, so the failure always comes with its explanation.

```console
$ vulnly scan.json --fail-on kev,critical
Report generated: reports/…_vulnerability_report.html (3 vulnerabilities)
  CRITICAL: 1  MEDIUM: 1  LOW: 1
  0 known exploited (KEV), 1 likely exploited (EPSS ≥ 10%)
Failing because of 1 critical
```

## Categories

| Category | Fails when |
| --- | --- |
| `kev` | a finding is known exploited |
| `epss` | a finding is likely exploited (EPSS at or over the threshold) |
| `critical` | a finding is rated critical |
| `high` | a finding is rated critical or high |
| `fixable` | a finding has a fix available |

## A gate that can't be waved through

A `kev` or `epss` gate **fails** when that data couldn't be looked up, rather than passing, so a network outage or `--no-enrich` can't let a build through unchecked:

```console
$ vulnly scan.json --no-enrich --fail-on kev
Failing: couldn't check kev (enrichment is turned off)
```

On an air-gapped runner, pass downloaded copies with `--kev` and `--epss`; see [Offline and air-gapped hosts](offline.md).

## Which to use

- **`kev`** is the quietest useful gate: anything it catches is being exploited now.
- **`epss`** adds the findings most likely to be exploited soon. Tune it with `--epss-threshold`.
- **`critical`** and **`high`** fail on severity alone, which on a typical base image is most builds. Use them where you've already brought the count down.
- **`fixable`** fails whenever a fix exists, which suits a scheduled job better than every push.

Findings ruled out by [VEX](vex.md) don't count towards any gate.

## GitHub Actions

Vulnly has no action of its own; run it after your scanner and keep the report as an artifact:

```yaml
name: Vulnerability report
on: [push]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t app:${{ github.sha }} .
      - uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: app:${{ github.sha }}
          format: json
          output: trivy.json
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pipx run vulnly trivy.json -o vulnly-report.html --fail-on kev,epss
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: vulnly-report
          path: vulnly-report.html
```

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | report written, and nothing in `--fail-on` occurred |
| `1` | a `--fail-on` category occurred, or couldn't be checked |
| `2` | the input couldn't be read or understood, or bad command-line usage |

As with Lockly, Basely and Sbomly, an input Vulnly can't read exits `2`, so a broken pipeline can't pass for a gate result. Earlier versions exited `1`.

## Reading the result in a script

`--json` gives the gate's result as data: `fail_on.triggered` has each category that fired with its count, and `fail_on.unchecked` those that couldn't be checked. See [JSON output](../reference/cli.md#json-output).

```bash
vulnly trivy.json -o vulnly-report.html --json vulnly.json --fail-on kev,epss
jq '.fail_on' vulnly.json
```
