# Accurate findings: only what was observed

In the next release, **0.3.23**, published to PyPI when the pull request is merged (`pip install -U pentest-agent`).

A finding must say what the scanner saw, not what it guessed. Three checks were tightened.

## File upload forms

| Situation | Before | Now |
| --- | --- | --- |
| The file input has `accept=".pdf,.png"` | `accept=*` (the attribute was never read) | `accept=.pdf,.png` |
| The file input has no `accept` attribute | `accept=*` | `accept attribute not set` (types not restricted client-side) |
| The form came from a page that answered 401 / 403 / 404 / 5xx | reported like a real form, and upload tests were sent | **`form not observed (HTTP 403)`**, low confidence, no upload test sent |

## HTTP methods (WSTG-CONF-06)

Only risky or unexpected methods are a finding: PUT, DELETE, PATCH, TRACE, TRACK, CONNECT, DEBUG and the
WebDAV methods (PROPFIND, PROPPATCH, MKCOL, COPY, MOVE, LOCK, UNLOCK). Method names are matched whole, never
as part of another word. An `Allow` header that lists only GET, HEAD, OPTIONS or POST is correct and is not
reported: before, the probe step reported any `Allow` header, even a single-method `Allow: GET`. Both the
scan engine and the probe step now report the same finding, "Risky HTTP methods advertised", so they merge
into one.

## Backend endpoints referenced by the frontend

JavaScript template literals are no longer listed as URLs:

| In the site's JavaScript | Listed as |
| --- | --- |
| `` `/api/clicks?${query}` `` | `/api/clicks` (the path is real, the query was a placeholder) |
| `` `/api/users/${id}` ``, `"/api/users/{{id}}"`, `"/api/users/{id}"` | left out (no real URL is known) |
| `"/api/health"` | `/api/health` |
