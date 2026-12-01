---
title: Logo and theme
description: Put your own logo on reports and choose the theme they open in.
---

# Logo and theme

## Your logo

`--logo` puts your own image in the report header, embedded as a data URI so the report stays one file:

```console
$ vulnly scan.json --logo company-logo.png
```

| Constraint | Limit |
| --- | --- |
| file size | 2 MB at most |
| dimensions | 512 × 512 px at most |
| recommended | 128 × 128 to 256 × 256 px |
| formats | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.webp`, `.ico` |

A logo over the limits prints a warning, and the report uses the Vulnly logo instead.

## Theme

Reports open in the dark theme by default:

```console
$ vulnly scan.json --theme light
```

Every report carries both themes, so readers can switch with the toggle in the header whichever one it was generated in. Their choice is remembered per browser.
