---
title: Input formats
description: The JSON formats Vulnly reads, how each is detected, and the simple format for your own tools.
---

# Input formats

Vulnly detects the format from the JSON's shape. `--source` makes it explicit, and an input that doesn't match the source you name is an error. See [Scanners](../guides/scanners.md) for the commands that produce each one.

| Format | `--source` |
| --- | --- |
| Trivy (`trivy image -f json`) | `trivy` |
| Grype (`grype -o json`) | `grype` |
| Snyk (`snyk container test --json`) | `snyk` |
| Cloudsmith CLI | `cloudsmith` |
| Cloudsmith v2 API (OSV) | `cloudsmith-osv` |
| Cloudsmith repository summary | detected automatically |
| Simple format | detected automatically |

## Cloudsmith CLI

The tool reads the namespace, repository, package, scan target and every result:

```json
{
  "data": {
    "package": {"name": "log4j", "version": "28a05d8e…"},
    "scans": [
      {
        "target": "Java", "type": "jar",
        "results": [
          {
            "vulnerability_id": "CVE-2021-45046",
            "severity": "Critical",
            "title": "DoS in log4j 2.x…",
            "package_name": "org.apache.logging.log4j:log4j-core",
            "affected_version": {"version": "2.8.1"},
            "fixed_version": {"version": "2.16.0, 2.12.2"}
          }
        ]
      }
    ]
  }
}
```

## Cloudsmith v2 API (OSV)

The response from `GET /v2/packages/{package_slug_perm}/vulnerabilities/`. Vulnly reads Cloudsmith's precomputed `best_severity`, falling back to the OSV `severity` arrays, plus the affected package and its version ranges.

Two things differ from scanner output, because of what OSV is:

- **The affected version is a range**, such as `>=2.0-beta9 <2.15.0`, not the version installed. OSV says which versions an advisory applies to. `GIT` commit ranges are skipped in favour of `SEMVER` and `ECOSYSTEM` ones, and a record with no ranges falls back to its listed `versions`.
- **The payload names no package.** Fill in the header with `--package`, `--package-version` and `--repository`.

Records flagged `is_malware` are reported as critical: they carry no CVSS vector, so they'd otherwise sort below lesser findings.

## Cloudsmith repository summary

A repository-level summary produces a repository overview report instead of a per-package one: status cards, total severities, a status chart and a package table.

```json
{
  "data": {
    "owner": "my-org",
    "repository": "production",
    "packages": [
      {
        "package": "cloudsmith.io/jdk:9ea72e62…",
        "slug_perm": "XXVmdsZn7OEh",
        "status": "vulnerable",
        "vulnerabilities": {"critical": 0, "high": 0, "medium": 2, "low": 1, "unknown": 0}
      }
    ]
  }
}
```

`status` is one of `vulnerable`, `no_issues_found` or `no_scan`.

## Simple format

A flat format for your own tools:

```json
{
  "scan_date": "2026-03-13",
  "repository": "my-org/production-repo",
  "package_name": "my-application",
  "package_version": "1.4.2",
  "package_format": "Docker",
  "scan_target": "debian 9.4",
  "vulnerabilities": [
    {
      "severity": "critical",
      "identifier": "CVE-2026-1234",
      "package": "openssl",
      "affected_version": "1.1.1t",
      "fixed_version": "1.1.1u",
      "title": "Heap buffer overflow in OpenSSL",
      "cvss": 9.8
    }
  ]
}
```

### Top-level fields

| Field | Required | |
| --- | --- | --- |
| `scan_date` | yes | `YYYY-MM-DD` |
| `repository` | yes | namespace/repository path |
| `package_name` | yes | the scanned package |
| `package_version` | yes | its version |
| `package_format` | no | e.g. `Docker`, `Maven`; default `Unknown` |
| `scan_target` | no | OS or platform, e.g. `debian 9.4`; default `Unknown` |
| `package_size` | no | human-readable, e.g. `~77.4 MB`; default `Unknown` |
| `scan_id` | no | default `N/A` |
| `vulnerabilities` | yes | array of findings |

### Finding fields

| Field | Required | |
| --- | --- | --- |
| `severity` | yes | `critical`, `high`, `medium` or `low`, any case |
| `identifier` | yes | CVE or other ID; CVEs link to NVD, GHSAs to GitHub Advisories |
| `package` | yes | the affected dependency |
| `affected_version` | no | the vulnerable version |
| `fixed_version` | no | the version with the fix; omit or `"N/A"` if none |
| `title` | no | short description; generated if omitted |
| `cvss` | no | CVSS score, e.g. `9.8` |

## Untrusted input

Vulnly treats every input as untrusted: titles and package names come from vulnerability feeds. Nothing from the input is rendered as markup, and CSV exports are safe to open in a spreadsheet. Malformed data gets a warning rather than a broken report.
