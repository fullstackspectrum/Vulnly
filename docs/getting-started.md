---
title: Getting started
description: Install Vulnly, turn a scan into a report, and read it.
---

# Your first report

Vulnly reads a scanner's JSON output and writes one HTML file you can open, share or archive.

## Install

```bash
pip install vulnly
```

Needs Python 3.10 or newer, and nothing else. Homebrew works too: see [Install](install.md).

## Scan something

Any of Trivy, Grype, Snyk or Cloudsmith works. With Grype:

```console
$ grype nginx:latest -o json > scan.json
```

## Make the report

```console
$ vulnly scan.json
Report generated: reports/nginx_latest_..._grype_vulnerability_report.html (3 vulnerabilities)
  CRITICAL: 1  MEDIUM: 1  LOW: 1
  0 known exploited (KEV), 1 likely exploited (EPSS ≥ 10%)
```

Vulnly works out which scanner wrote the file, writes the report into `reports/` (use `-o report.html` to choose the path), and prints a severity breakdown. The second line counts findings that are being exploited in the wild, or are likely to be.

You can also pipe a scan straight in:

```console
$ grype nginx:latest -o json | vulnly -
```

> [!NOTE]
> Generating a report looks up KEV and EPSS data over the network. The report itself never makes a request. To generate with no network at all, see [Offline and air-gapped hosts](guides/offline.md).

## Read the report

Open the HTML file in any browser.

1. **The stat cards** count every finding, the fixable ones, the known exploited and likely exploited ones, then each severity.
2. **The executive summary** says in a sentence or two how urgent this is, leading with anything known to be exploited.
3. **Top affected packages** shows where findings are concentrated. One bad dependency usually dominates a scan.
4. **The table** opens in priority order: known exploited (tagged `KEV`), then likely exploited, then severity. Search, filter, sort and export it as CSV.

![The findings table, opening with known exploited findings](../assets/readme/example2.jpg)

More on each part in [The report](reference/report.md).

## Next

- Pipe from your scanner, including Cloudsmith: [Scanners](guides/scanners.md).
- Why that order: [Prioritising findings](guides/prioritising.md).
- Fail a build on exploited findings: [Fail a build](guides/ci-gating.md).
