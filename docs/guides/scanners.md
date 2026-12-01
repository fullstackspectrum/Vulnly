---
title: Scanners
description: Feed Vulnly from Trivy, Grype, Snyk, the Cloudsmith CLI or Cloudsmith's v2 API.
---

# Scanners

Vulnly works out which scanner wrote the JSON. To be explicit, pass `--source`; if the input doesn't match, Vulnly stops with an error rather than guessing.

| Scanner | `--source` | Command |
| --- | --- | --- |
| Trivy | `trivy` | `trivy image -f json IMAGE` |
| Grype | `grype` | `grype IMAGE -o json` |
| Snyk | `snyk` | `snyk container test IMAGE --json` |
| Cloudsmith CLI | `cloudsmith` | `cloudsmith vulnerabilities WORKSPACE/REPO/PACKAGE --output-format json` |
| Cloudsmith v2 API | `cloudsmith-osv` | see below |

Every one can be piped straight in with `-` as the input.

## Trivy

```console
$ trivy image -f json nginx:latest | vulnly --source trivy -
```

## Grype

```console
$ grype nginx:latest -o json | vulnly --source grype -
```

## Snyk

```console
$ snyk container test nginx:latest --json | vulnly --source snyk -
```

Snyk lists a vulnerability once per dependency path; Vulnly reports it once.

## Cloudsmith CLI

```console
$ cloudsmith vulnerabilities WORKSPACE/REPO/PACKAGE_IDENTIFIER --output-format json | vulnly -
```

## Cloudsmith vulnerabilities API (v2, OSV)

The [v2 vulnerabilities endpoint](https://docs.cloudsmith.com/api/packages/vulnerabilities/list) serves OSV advisory records for a package and supersedes the v1 data the CLI returns. It answers with advisories alone and names no package, so pass the package identity yourself:

```bash
curl -s -H "X-Api-Key: $CLOUDSMITH_API_KEY" \
  "https://api.cloudsmith.io/v2/packages/PACKAGE_SLUG_PERM/vulnerabilities/" \
| vulnly --source cloudsmith-osv - \
    --repository WORKSPACE/REPO --package log4j --package-version 2.14.1
```

The endpoint is paginated (`page`, `page_size`) and filters on the server by `threat_level`, `cvss_min`/`cvss_max`, `vulnerability_id` and `is_malware`. The report covers whatever the page contains, so raise `page_size` to get everything in one report.

How this format differs from scanner output is in [Input formats](../reference/input-formats.md#cloudsmith-v2-api-osv).

## Cloudsmith repository summaries

A Cloudsmith repository-level summary is detected automatically and produces a different report: package status cards (vulnerable, no issues, not scanned), total severities across the repository, and a searchable package table.

```console
$ vulnly repo_summary.json
```

## Anything else

Write the [simple format](../reference/input-formats.md#simple-format) from your own tool.

## Overriding the header

`--package`, `--package-version` and `--repository` replace whatever the input says in the report header. They exist for `cloudsmith-osv`, but work with any source.
