---
title: The report
description: What each part of a Vulnly report shows, and what readers can do in it.
---

# The report

A Vulnly report is one HTML file. It needs no server and no network: email it, attach it to a ticket, or archive it.

![The report summary](../../assets/readme/example.jpg)

## Summary

- **Stat cards**: total, fixable, known exploited and likely exploited findings, then one per severity.
- **Severity chart**: a doughnut of findings by severity.
- **Executive summary**: a short paragraph and an alert that tells apart urgent findings, routine ones and a clean scan, leading with known exploited findings when there are any.
- **Scan details**: the package, version, repository, scanner and scan date.

## Top affected packages

Packages ranked by how many findings they carry. One dependency usually accounts for most of a scan, and this is where to see it.

## Findings table

![The findings table](../../assets/readme/example2.jpg)

| Column | |
| --- | --- |
| CVE / Advisory ID | CVE IDs link to NVD, GHSA IDs to GitHub Advisories |
| Package | the affected dependency |
| Title / Description | from the advisory, or generated |
| Severity | from the scanner, or scored from the CVSS vector |
| CVSS | 3.x or 4.0 score |
| Exploitation | `KEV` tag with date added and ransomware use; EPSS probability and percentile |
| Affected Version, Fixed Version | what's installed and what fixes it |

The table opens in [priority order](../guides/prioritising.md). Readers can:

- search across every column,
- filter by severity, and toggle fixable, known exploited and likely exploited,
- sort any column, and page through large scans,
- export the current filtered view as CSV, with KEV, EPSS and VEX columns.

## Ruled out by VEX

When `--vex` takes findings out, they're listed under the table with each statement's justification. See [VEX](../guides/vex.md).

## Repository summary reports

A [Cloudsmith repository summary](input-formats.md#cloudsmith-repository-summary) gets its own report: package status cards (vulnerable, no issues, not scanned), total severities across the repository, a status chart, and a searchable, filterable package table.

## Themes

Dark by default, light with `--theme light`, and a toggle in the header to switch. See [Logo and theme](../guides/branding.md).
