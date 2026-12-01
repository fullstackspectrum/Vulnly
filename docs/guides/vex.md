---
title: VEX
description: Apply OpenVEX statements so findings your team has ruled out leave the counts, with the reason kept.
---

# VEX

If your team has decided some findings don't apply, for example the vulnerable function is never called, record it in an [OpenVEX](https://openvex.dev) document and pass it with `--vex`:

```console
$ vulnly scan.json --vex exceptions.openvex.json
```

`--vex` can be repeated.

## What each status does

| Status | Effect |
| --- | --- |
| `not_affected` | leaves the counts, the chart and the table; listed under the table with the statement's justification |
| `fixed` | the same as `not_affected` |
| `under_investigation` | stays in the report, tagged |
| `affected` | no change |

Nothing disappears silently: every finding VEX takes out is listed with its reason, and the terminal summary counts them.

## Scope

A statement that names packages (by purl, including subcomponents) applies only to findings in those packages. A statement that names only the vulnerability applies to every finding with that ID or one of its aliases. When two statements cover the same finding, the later one wins, as OpenVEX intends.

## Formats

Plain OpenVEX JSON, and OpenVEX wrapped in an in-toto attestation or a DSSE envelope, as signing tools produce.

## Gates

Findings VEX takes out don't count towards [`--fail-on`](ci-gating.md).
