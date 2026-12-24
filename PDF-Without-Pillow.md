# PDF reports without Pillow

In the next release, **0.3.32**.

## Why

The PDF report was drawn with `reportlab`, and reportlab imports `Pillow` on every import, even for
reports without images. Pillow 13.0.0 and every earlier version have an advisory with no fixed release yet
([GHSA-rr9w-vmjp-9cg9](https://github.com/advisories/GHSA-rr9w-vmjp-9cg9): `ImageMath` integer divide or
modulo by -1 on a crafted 32-bit image crashes the process). ScopeGuard never called `ImageMath` and only
opens its own logo, so it could not be triggered here, but the package still came with every install.

## What changed

- `scopeguard/pdf_writer.py` writes the PDF with the Python standard library only. `reportlab` and `Pillow`
  are no longer dependencies (two fewer packages: 123 instead of 125).
- The report looks the same: the cover band with the logo, the severity strip, tables, severity badges,
  `[Sn]` citations that jump to their source, validated `http(s)` links, a header and "Page X of Y" on every
  later page, About the author and the closing note.
- It is faster for large reports: 8000 findings take about 17 seconds instead of about 80.
- The standard-library `scopeguard` command (`--url`, `--simulate`) now always writes `report.pdf`; it no
  longer needs an extra package for it.

## Safety

- Text from the scanned site or a model is only ever written as an escaped string, so it cannot add PDF
  operators. Control characters are dropped; characters outside the core fonts' set become `?`.
- Only the logo shipped with the package is embedded (JPEG as is, PNG decoded with `zlib`). An image it
  cannot read is left out; nothing from the scanned site is ever drawn as an image.
- The file is deterministic: the same report gives the same bytes (no dates, no random ids).

## Fonts

The PDF uses the four core fonts every PDF viewer has (Helvetica, Helvetica Bold, Helvetica Oblique,
Courier), so nothing is embedded. Their glyph widths come from Adobe's Core 14 AFM metrics; Adobe's notice
is kept in `src/scopeguard/pdf_fonts.py` and in `THIRD_PARTY_NOTICES.md`.
