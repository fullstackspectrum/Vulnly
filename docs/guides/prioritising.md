---
title: Prioritising findings
description: How Vulnly uses KEV and EPSS to put the findings worth fixing first at the top.
---

# Prioritising findings

A scan with a thousand findings doesn't need a thousand fixes this week. Vulnly adds two signals to every finding with a CVE, and puts the table in that order.

## Known exploited (KEV)

The CVE is in CISA's [Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) catalogue, so it's being exploited in the wild. The row gets a `KEV` tag, with the date CISA added it and whether it's linked to ransomware.

## Likely exploited (EPSS)

FIRST's [EPSS](https://www.first.org/epss/) gives the probability that a CVE is exploited in the next 30 days. A score of 10% or more counts as likely exploited; that's roughly the top 5% of all scored CVEs. Change the threshold with `--epss-threshold`:

```console
$ vulnly scan.json --epss-threshold 0.05
```

Every finding shows its EPSS probability and percentile in the Exploitation column.

## The order

The table opens with:

1. known exploited findings,
2. then likely exploited ones,
3. then everything else by severity,

with EPSS and then CVSS breaking ties. The executive summary and the alert at the top lead with known exploited findings when there are any.

`--sort severity` orders by severity alone, as reports did before 1.3.

## Findings without a CVE

KEV and EPSS are keyed by CVE. GHSA and Snyk findings are matched through the CVE aliases the scanner reports; a finding with no CVE alias gets neither signal and sorts by severity.

## Severity and scores

When a source gives only a CVSS vector, Vulnly scores it (CVSS 3.x and 4.0) to get the score and severity. Severity labels outside the report's five levels, such as `negligible` or `moderate`, are mapped onto them.

## Where the data comes from

KEV and EPSS are downloaded when the report is generated, cached for a day, and embedded in the report. See [Offline and air-gapped hosts](offline.md) for using downloaded copies, or turning the lookups off.
