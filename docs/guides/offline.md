---
title: Offline and air-gapped hosts
description: What Vulnly contacts while generating a report, and how to generate with no network at all.
---

# Offline and air-gapped hosts

There are two sides to this: opening a report, and generating one.

## Opening a report: never online

A report makes **no network requests when opened**. Everything it needs is embedded:

| Asset | Source | Licence |
| --- | --- | --- |
| Charts | Chart.js 4.4.0, bundled and inlined | MIT |
| Fonts | Space Grotesk and JetBrains Mono, variable, latin subset | SIL OFL 1.1 |
| Logo | embedded as a data URI | |

So a report renders the same on an air-gapped host, in a locked-down browser, and years later from an archive. Opening one tells no third party that you did. CVE and GHSA IDs link to NVD and GitHub Advisories, but nothing is fetched unless the reader clicks.

## Generating a report: online by default

Since 1.3.0, generating a report contacts:

| Service | For | Turn off with |
| --- | --- | --- |
| CISA | the KEV catalogue | `--no-enrich`, `VULNLY_NO_ENRICH=1`, or `--kev FILE` |
| FIRST | EPSS scores | `--no-enrich`, `VULNLY_NO_ENRICH=1`, or `--epss FILE` |
| PyPI | the update check, in a terminal only | `VULNLY_NO_UPDATE_CHECK=1` |

KEV and EPSS are cached for a day in `~/.cache/vulnly` (or `$XDG_CACHE_HOME/vulnly`, or `$VULNLY_CACHE_DIR`). Each lookup gives up after 5 seconds without a response; a slow download that's still making progress isn't cut off. If a lookup fails, the report is generated anyway and says the data is missing.

## On an air-gapped host

Download the data somewhere with access, carry it across, and pass it in. You keep the KEV and EPSS ranking:

```bash
curl -LO https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
curl -LO https://epss.empiricalsecurity.com/epss_scores-current.csv.gz
```

```console
$ vulnly scan.json --kev known_exploited_vulnerabilities.json --epss epss_scores-current.csv.gz
```

`--epss` takes FIRST's daily CSV, plain or gzipped.

## No network, no ranking

```console
$ VULNLY_NO_ENRICH=1 VULNLY_NO_UPDATE_CHECK=1 vulnly scan.json
```

The report is ordered by severity alone, and a `kev` or `epss` gate fails rather than passes. See [Fail a build](ci-gating.md#a-gate-that-cant-be-waved-through).
