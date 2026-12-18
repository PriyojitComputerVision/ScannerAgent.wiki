# Report styling and a fresh favicon

In the next release, **0.3.25**.

## A changed favicon shows at once

Browsers keep tab icons in their own cache, keyed by the icon's URL. That cache ignores
`Cache-Control: no-store`, so after the icon file changes, a tab can keep showing the old one for days.

The console (`pentest-agent`, `scopeguard-demo`) and the MCP chat page now add the file's version to every
asset link in the pages they serve (the page itself and the 404 / 403 pages):

```html
<link rel="icon" href="/ui/favicon.png?v=3f9c0a1b2d4e">
<script src="/ui/app.js?v=8be41c07d2a9" defer></script>
```

The version is the first 12 hex digits of the file's SHA-256, worked out again when the file's size or time
changes. A new file has a new URL, so the browser loads it at once. The server ignores the `?v=` part, and
nothing needs to be cleared by hand. To change the icon, replace
`src/pentest_agent/webui/favicon/favicon.png` and reload the page.

## Excel report (`report.xlsx`)

- Every table cell has a border. Header rows and the title have a bold navy one.
- Severities are coloured badges with the same colours as the Word and PDF reports: critical dark red,
  high red, medium orange, low blue, info grey. Red-flag levels use them too (error, warn, note).
- Rows are striped, so long tables stay easy to follow.
- **About the author** is a box with a bold green border, the author's photo and clickable links (website,
  GitHub, project, PyPI). It sits at the end of the Summary sheet, so it is seen without opening another tab,
  and on the About sheet.
- Cells still hold text only, never formulas (CWE-1236). The links are fixed ones from the report's branding,
  never text from a scanned site.

## Word report (`report.docx`)

- Every table has a bold 1.5 pt navy outer border and thin inner lines.
- The ASVS and framework tables are striped.
- **About the author** is a framed box with a bold green border: the photo on the left; the name, text and
  links on the right.
