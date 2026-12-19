# New version notice

In the next release, **0.3.29**.

When a newer ScopeGuard release is on PyPI, the commands say so in the terminal:

```text
╭─────────────────────────────────────────────────╮
│  ↑ New version of ScopeGuard Scanner available  │
│  0.3.29  →  0.3.30                              │
│  Runs on Python 3.12, 3.13 and 3.14             │
│  Update:  pip install -U pentest-agent          │
╰─────────────────────────────────────────────────╯
```

`pentest-agent`, `scopeguard-demo` and `scopeguard` print the box on stderr (in colour on a terminal;
plain ASCII where the console cannot show box characters, e.g. an old Windows code page; no colour with
`NO_COLOR` or when the output goes to a file). `scopeguard-mcp` writes one line to its log, because its
stdout is the MCP channel. The browser console does not show it.

## Which Python versions

The box names the Python versions the **new** release runs on, read from its PyPI page. If the Python
you are using is not one of them, the box says so: install a supported Python before you update.

## What is sent, and when

- One anonymous `GET https://pypi.org/pypi/pentest-agent/json`, at most once a day. No account, no
  machine id, nothing about you or your scans. PyPI sees your IP address, as with any `pip install`.
- The answer is kept in `~/.cache/scopeguard/update-check.json` (`UPDATE_CHECK_CACHE` moves it). Every
  start shows the kept answer at once, without a request; a new request runs in the background only when
  the answer is a day old. A start never waits for it.

## Offline or blocked

- No internet: no box and no error; no new attempt for a day.
- Allowed once, then blocked: the last answer is shown with its date ("as of 2026-12-19").
- A slow network: the request gives up after 3 seconds.

## Turning it off

`UPDATE_CHECK=false` in `.env` or the environment. It is already off in CI (`CI` set) and in the Docker
images: update an image by pulling a new one.

## For agents (MCP)

`scan_policy.version` holds this server's version (`current`, `runs_on`, `python`) and, from the last
daily check, `latest`, `newer`, `latest_runs_on`, `python_supported_by_latest`, `as_of` and `notice`
(the sentence to pass on), plus `update_check` ("on" or "off: why"). Reading it sends no request. The
agent skill tells the user once when `newer` is true and never updates anything itself.
