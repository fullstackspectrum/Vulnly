---
title: Overview
description: What Vulnly reads, what its report shows, and where to start.
---

# Vulnly

Vulnly turns a vulnerability scan into one HTML report that anyone can open. It reads JSON from Trivy, Grype, Snyk and Cloudsmith, checks every finding against CISA's Known Exploited Vulnerabilities catalogue and FIRST's EPSS scores, and opens the table in the order you should fix things.

![The Vulnly report summary for nginx:1.21](../assets/readme/example.jpg)

## What you get

- **One self-contained file.** Fonts, charts and logo are embedded, so the report opens with no network access, on an air-gapped host or years later from an archive.
- **Priority order.** Known exploited findings first, then likely exploited, then severity. See [Prioritising findings](guides/prioritising.md).
- **VEX.** Findings your team has ruled out leave the counts, and stay listed with the reason. See [VEX](guides/vex.md).
- **A CI gate.** `--fail-on kev,epss,critical,high,fixable`. See [Fail a build](guides/ci-gating.md).
- **A report people can work in:** search, filters, sortable columns, CSV export, and a light/dark toggle. See [The report](reference/report.md).

## What it reads

Trivy, Grype, Snyk, Cloudsmith's CLI output and its v2 OSV API, Cloudsmith repository summaries, and a simple JSON format for your own tools. See [Scanners](guides/scanners.md) and [Input formats](reference/input-formats.md).

## Where to start

- New to Vulnly: [Getting started](getting-started.md).
- On a host with no internet: [Offline and air-gapped hosts](guides/offline.md).

Vulnly has no runtime dependencies and needs Python 3.10 or later.
