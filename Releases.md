# Releases

ScopeGuard is published on PyPI as [`pentest-agent`](https://pypi.org/project/pentest-agent/).
Every release is a GitHub release `vX.Y.Z` on `main`; publishing it runs the tests, the
`scopeguard --simulate` self-test on Python 3.12, 3.13 and 3.14, and uploads to PyPI.

```bash
pip install -U pentest-agent        # Python 3.12, 3.13 or 3.14
scopeguard-pycheck                  # is this Python supported?
```

Full notes for every version: [GitHub releases](https://github.com/PriyojitComputerVision/ScannerAgent/releases).

## 0.3.9 (latest)

**Stronger hashes** ([details](Code-Scanning-and-Security-Hardening))
- MFA recovery codes are stored as salted scrypt hashes, like passwords, no longer as plain SHA-256.
  Recovery codes made with 0.3.8 or earlier no longer work: make new ones in your profile. TOTP codes
  and an admin MFA reset still work.
- The LLM call counter identifies each API key by an scrypt fingerprint (never the key). After the
  upgrade, today's count for each key starts again from 0 once.
- The token between password and MFA code is checked in constant time and never hashed or stored outside memory.
- Fixes GitHub code-scanning alerts `py/weak-sensitive-data-hashing`.
- Dependency updates: fastapi 0.165.1, langgraph 1.2.25, langsmith 0.16.8, pycryptodome 4.7.0,
  pydantic-settings 2.16.4.

## 0.3.8

**User accounts, admin panel and MFA** ([details](User-Accounts-and-Own-LLM-Key))
- The console opens on sign-in / create account. New accounts wait for an admin's approval, and MFA
  (TOTP) is supported.
- The MCP chat page has the same sign-in, plus a **Create account** tab (pending until approved,
  marked as asked for on the chat page).
- The first start asks for the first admin (or `SCOPEGUARD_ADMIN_*` without a terminal);
  `pentest-auth users create-admin` adds more admins.

**Your own LLM key**
- Profile (person icon): save a Groq or OpenRouter key and model, tested first and stored encrypted.
- LLM source **My key** means no daily scan limit, on the console, MCP / A2A clients and the MCP
  chat page. **System LLM** means the normal allowances, with today's count as it stands.
- Stored as one row per account in `sg_llm_keys` (PostgreSQL), with `set_via` scanner / mcp / a2a.
- MCP / A2A: `scan_policy.my_llm`.

**Also**
- The LLM call counter is kept per API-key hash in PostgreSQL, so a new key starts from 0.
- The admin's LLM switch works while scans run; running scans keep their LLM.
- `HTTP_MAX_ACTIVE` default is now 50.
- Pages crawled counts only real pages (2xx, not a bot challenge).
- The profile panels and the header are mobile-friendly.

## 0.3.7

**MCP chatbot: "please wait while we reconnect"** ([details](MCP-Chatbot))
- Once MCP has been green, a scanner that stops answering (restarting after you add a host on the
  Allowed targets bar, or a dropped connection) shows **reconnecting: please wait** instead of
  "not available". The chat note says "please wait while we reconnect to the scanner." (not an
  error), and a scan request gets "Please wait while we reconnect to the scanner. I cannot process
  this request now; ask again once the MCP status at the top of the page turns green." It keeps
  trying and turns green on its own.
- While MCP is down, the note no longer says the chat cannot process requests: scan requests wait,
  other questions are still answered.
- README: the chatbot section, `scopeguard-pycheck`, the latest release and the Python version policy.

## 0.3.6

**MCP chatbot** ([details](MCP-Chatbot))
- Starts at once without waiting for the scanner; the MCP light is red until the scanner's MCP
  answers, then green. MCP only (no A2A in the chatbot).
- Every MCP tool can be switched on or off from the page; if a required tool (`scan_policy`,
  `start_scan`, `watch_scan` by default) is off or missing, MCP as a whole is red.
- While MCP is down, ordinary questions are still answered; anything about a scan (website links,
  code in any form, git links) gets "I cannot process this request now" without a model call.
- Hosts added on the Allowed targets bar while the scanner is starting are kept and applied once it
  is up.

**Kubernetes sandbox** ([details](Kubernetes-Sandbox-Lifecycle))
- Ctrl+C closes it at once: running kubectl / kind / docker commands end, the server's Jobs are
  deleted, a half-made cluster is removed, and the kind node is stopped unless another ScopeGuard
  server still uses it.
- Bring-up repairs itself: the kubeconfig follows the kind node's new API port after a restart, and
  a node left by an interrupted `kind create` is recreated instead of waited on.

**Python version policy** ([details](Python-Versions))
- `scopeguard-pycheck`: 3.12, 3.13 and 3.14 are supported; 3.15 and later are work in progress
  (contributions welcome); 3.11 and earlier are not accepted for further development.

## 0.3.5

- **No LLM, per server or per scan:** a console switch, a scan-form toggle and `use_llm: false`
  over MCP and A2A run every step on its deterministic fallback; one daily call count is shared by
  the console, MCP, A2A and the chatbot.
- **Scan time in every report:** started at, ended at and total span (UTC).
- **Bot protection reported, not scanned:** a Vercel or Cloudflare challenge is named in a red flag
  with how to let the scanner in; it is never solved or evaded.
- **Fewer false positives:** one finding per JavaScript issue and line, "No security.txt" only when
  the site really answered.
- **PostgreSQL checkpoint store** ([details](Checkpoint-Storage)): `pip install "pentest-agent[postgres]"`.
- **DNS rebinding:** one checked endpoint per host for the whole scan.

## Earlier

| Version | Highlights |
| --- | --- |
| 0.3.4 | Runs on Python 3.12, 3.13 and 3.14. |
| 0.3.3 | Opt-in CodeQL in the code check. |
| 0.3.2 | Hardening from GitHub code scanning ([details](Code-Scanning-and-Security-Hardening)). |
| 0.3.0 – 0.3.1 | HTTPS that adapts to the machine, your own certificate, no credentials in cleartext (CWE-319), the operating system's trust store. |
| 0.2.0 | Groq or OpenRouter with daily caps, a prompt-injection guard, roles and attributes checked on every tool call. |
