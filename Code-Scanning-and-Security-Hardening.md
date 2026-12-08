# Code scanning and security hardening

Applies from **0.3.2** (PyPI `pentest-agent`).

ScopeGuard is a security tool, so its own code is held to the same standard it applies to others.
The repository runs **GitHub code scanning (CodeQL)** and **secret scanning**. Alerts are fixed in the
code, not dismissed. This page lists the rules that keep them fixed: follow them when you change the
code, or the alerts come back.

## Rules at a glance

| Area | Rule | CodeQL rule it prevents |
| --- | --- | --- |
| Error messages | Send clients only text written for them: `exc.public` of a `PublicError`, never `str(exc)` | `py/stack-trace-exposure` |
| Report files | Find the folder in the reports directory's own listing, take the file name from a fixed table | `py/path-injection` |
| Redirects | Redirect only to a report folder that exists and the caller may read | `py/url-redirection` |
| Console requests | `api()` / `apiRaw()` accept only local paths; report links come from `reportFileUrl(name, kind)` | `js/request-forgery` |
| TLS | Every TLS context we create sets `minimum_version = ssl.TLSVersion.TLSv1_2`, in tests too | `py/insecure-protocol` |
| Response headers | Strip CR and LF from every header value before `send_header` | `py/http-response-splitting` |
| Logging | Don't put `secret`, `password` or `token` in the name of a variable or function whose value is printed or logged; masking helpers are called `redact_*` (e.g. `ws_client.redact_secrets`) | `py/clear-text-logging-sensitive-data` |
| Regular expressions | Write control-character sets as listed code points, not wide ranges | `py/overly-large-range` |
| Tests | Check URLs and host names with `x.count(host)` (strings, lists) or `{host} <= x` (sets), never `host in x` | `py/incomplete-url-substring-sanitization` |
| Hashing sensitive values | Passwords and short codes (recovery codes) get salted scrypt; a lookup fingerprint of a key gets scrypt with a fixed salt (cached); random high-entropy tokens are split into handle + secret and compared with `hmac.compare_digest`, not hashed. Never md5 / sha* / blake2 on them | `py/weak-sensitive-data-hashing` |
| Test fixtures | Build values that look like real keys at runtime (`"AIza" + "..."`) | secret scanning |

## Error messages: `PublicError`

`src/pentest_agent/public_error.py` defines `PublicError`. Its first argument is a message written for the
client, kept in `.public`. The refusal exceptions inherit from it:

- `api_auth.AuthError`: a missing, invalid or expired token
- `rbac.Forbidden` (and `abac.Denied`): a missing permission or access attribute
- `code_upload.UploadError`: an upload that was refused
- `admission.QueueFull` (and `QueueTimeout`): the server's queue is full (HTTP 429 / WebSocket `4429`)
- `PublicValueError`: input checks that are also pydantic validators, such as `code_source.normalize_git_url`

HTTP and WebSocket responses send `exc.public`. An unexpected failure sends a fixed text, and its details
go to the server log (`LOG_FILE`) and the scan's audit record:

| Situation | What the client sees |
| --- | --- |
| The run crashed | `Run crashed (internal error, see the server log).` and a hint to resume (close code `1011`) |
| The scan engine could not start | `The scan engine could not start (see the server log).` (close code `1011`) |
| A bad first WebSocket message | `Invalid initial message: not valid JSON` / `expected a JSON object` / `could not be read` (close code `4400`) |
| An MCP / A2A scan crashed | `get_scan` status `failed` with `error`, or A2A state `FAILED`, says `the scan crashed (internal error, see the server log); start it again` (`scan_service.CRASH_MESSAGE`) |

The full list of close codes is in [`docs/WEBSOCKET.md`](https://github.com/PriyojitComputerVision/ScannerAgent/blob/main/docs/WEBSOCKET.md), section 7.

## Reports: no paths from the request

`report_access.find_folder(root, name)` returns a report folder only when:

1. the name matches the report naming rule (`A-Z a-z 0-9 . _ -`, not starting with a dot), and
2. a folder with that exact name is in the reports directory's own listing and is not a symlink.

The file is then one of five fixed names: `report.html`, `report.pdf`, `report.md`, `report.json` or `report.docx`. The
browser routes (`/reports/<name>/...`) and MCP/A2A `get_report` all use this lookup. Another user's report
answers 404 exactly like a missing one, and `/reports/<name>` redirects only to a report you may read.

In the browser console, `localPath()` refuses anything that isn't a same-origin absolute path, and
`reportFileUrl(name, kind)` is the only place report links are built. URLs in server messages are only used
to read the folder name and file kind.

## TLS 1.2 minimum

Every TLS context the project creates requires TLS 1.2 or newer:

- local clients (`local_tls.client_context()`) and the protocol probe (`server_speaks_tls`)
- the OS trust-store wrappers (`config.use_system_trust_store`, and the chatbot's copy)
- the sandboxed engine's context for `TRUSTED_CA_FILES`
- the TLS contexts built in tests

## Response headers

The demo target (`simulated_target.py`), the CLI report server (`scopeguard.cli --serve`) and the chatbot UI
server strip CR and LF from header values, so a value can't add or split headers. The demo target's
open redirect stays: it is a planted issue the scanner must find.

## Secret scanning and test fixtures

A test value shaped like a real credential (for example a Google API key, `AIza` plus 35 characters) sets off
GitHub secret scanning even when it is fake. Build such values at runtime:

```python
("GOOGLE_API_KEY", "key: '" + "AIza" + "SyA1234567890abcdefghijklmnopqrstuv'", "AIza-short"),
```

An alert for a fake value that is already in git history won't close on its own: close it in
**Security → Secret scanning** as **Used in tests**.

## Handling a new alert

1. Read the data flow CodeQL shows (source → sink), not just the flagged line.
2. Fix the cause with one of the patterns above. If the pattern is new, add a row to the table on this page.
3. Run the tests for the code you touched (`uv run pytest tests/<file>.py`) and `uv run ruff check src tests`.
4. Push. The alert closes when CodeQL's next scan no longer finds it.
5. Dismiss an alert only when the behaviour is intended and documented on this page, such as the planted
   issues in the demo target.

To report a vulnerability in ScopeGuard itself, see [SECURITY.md](https://github.com/PriyojitComputerVision/ScannerAgent/blob/main/SECURITY.md).
