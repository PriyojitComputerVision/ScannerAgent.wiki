# Releases

ScopeGuard is published on PyPI as [`pentest-agent`](https://pypi.org/project/pentest-agent/).
Every release is a GitHub release `vX.Y.Z` on `main`. A merge runs the tests, then builds and starts
the Docker image, then publishes: the wheel's `scopeguard --simulate` self-test on Python 3.12, 3.13 and
3.14, and the upload to PyPI.

```bash
pip install -U pentest-agent        # Python 3.12, 3.13 or 3.14
scopeguard-pycheck                  # is this Python supported?
```

Full notes for every version: [GitHub releases](https://github.com/PriyojitComputerVision/ScannerAgent/releases).

## 0.3.33 (latest)

**MCP names every report file.** The MCP server's instructions to agents now say that `report_files` holds HTML, PDF, DOCX (Word), XLSX (Excel) and CSV links for the user. Before, they named only HTML and DOCX, so assistants offered only those two.

- `get_report` serves md and json to agents; when an agent asks for another format, the refusal now names all five files meant for people (`html/pdf/docx/xlsx/csv are for people; their paths are in the scan result`).
- No change to scans, reports, tools or A2A.

Upgrade: `pip install -U pentest-agent` (Python 3.12, 3.13 and 3.14). [GitHub release](https://github.com/PriyojitComputerVision/ScannerAgent/releases/tag/v0.3.33)

## 0.3.32

**PDF reports without reportlab and Pillow** ([details](PDF-Without-Pillow)). The PDF report is now written by ScopeGuard's own PDF writer, which uses only the Python standard library (`scopeguard/pdf_writer.py`).

- `reportlab` and `Pillow` are no longer dependencies. reportlab imported Pillow on every import, and Pillow had an advisory with no fixed version ([GHSA-rr9w-vmjp-9cg9](https://github.com/advisories/GHSA-rr9w-vmjp-9cg9)). Dependabot alert #1 is now closed as fixed.
- The report looks the same: cover with the logo, severity strip, tables, severity badges, `[Sn]` citation links, a header and "Page X of Y", and About the author.
- Large reports are about 5 times faster: 8000 findings take about 17 seconds instead of about 80.
- The standard-library `scopeguard` command now always writes `report.pdf`.
- Runtime packages: 123 instead of 125. Adobe's notice for the core-font widths is in `THIRD_PARTY_NOTICES.md`.

Upgrade: `pip install -U pentest-agent` (Python 3.12, 3.13 and 3.14). [GitHub release](https://github.com/PriyojitComputerVision/ScannerAgent/releases/tag/v0.3.32)

## 0.3.31

**Benchmarks, and no finding caps** ([details](Benchmark))
- `scripts/benchmark.py` scores ScopeGuard on OWASP BenchmarkPython (1230 test cases) and on two website targets, and ranks it against Bandit, Bearer, Semgrep and OWASP ZAP. The results are written as a scorecard and an Excel workbook, run on this machine or entirely in Docker; `pytest --benchmark` runs the code benchmark as a test.
- Code (SAST): ScopeGuard is first, with a score of 24.6%, against Bandit 16.5%, Bearer 10.9% and Semgrep `p/python` 4.6%.
- No finding caps in the code step or the website JavaScript check. The benchmark showed the 150-per-tool cap dropping every low-severity weak-random hit.
- Websites: ScopeGuard finds 14 / 14 planted issues on the built-in app, with or without the LLM; ZAP baseline finds 4.
- Probes now reach their pages when the target URL has a path (they went under it, e.g. `/benchmark/Index.html/benchmark/...`).
- Word reports with thousands of findings are written in linear time (8000 findings: about 2 minutes instead of 10).

**Automatic OpenRouter model switching** ([details](OpenRouter-Model-Switching))
- `OPENROUTER_FALLBACK_MODELS` (each optionally `model=max_tokens`): when the main model fails on the provider's side, the same request goes to the next model, for every LLM step and every entry point (console, MCP, A2A); `scan_policy.llm.fallback_models` lists the chain.
- The probe planner also accepts a plain JSON answer, validated by Pydantic v2, so models without structured output still plan; a blank `query_parameter` no longer refuses the whole plan.
- The log shows the upstream provider's full error (it was cut at 200 characters).

## 0.3.30

**Only code on main is released** ([details](Release-After-Docker-Image#only-code-on-main))
- A new first job, "Code is on main", stops the release chain for a Run workflow on another branch or a release tag on a commit outside `main`, before any test, image build or upload.
- Every job checks out the event's own commit, never one passed between jobs (fixes the CodeQL alert actions/cache-poisoning/poisonable-step).

## 0.3.29

**New version notice in the terminal** ([details](New-Version-Notice))
- `pentest-agent`, `scopeguard-demo`, `scopeguard` and `scopeguard-mcp` show a framed box when PyPI has a newer release: the new version, the Python versions it runs on and `pip install -U pentest-agent`.
- One anonymous request to PyPI at most once a day, cached; silent when offline or blocked; off with `UPDATE_CHECK=false`, and in CI and Docker.
- MCP agents (and the agent skill) read it in `scan_policy.version`. The browser console does not show it.

## 0.3.28

**Releases wait for the Docker image** ([details](Release-After-Docker-Image))
- `main` runs Tests, then the Docker image, then Publish to PyPI; each starts only after the previous one passed.
- Tests that read files outside the image (`docs/`, `chatbots/`, `Dockerfile`, `.github/`) are skipped inside it.
- A version bump keeps the cached dependency and Chromium layers.
- The agent skill covers lock files from every code source, the most severe findings kept per tool and `# noqa` codes.

## 0.3.27

**Faster Docker starts, a smaller image and fewer release checks** ([details](Faster-Docker-and-Releases))
- The Docker image runs pytest once at build time and skips it on every start with the same code.
- The health check probes every 5 s while the container starts.
- The final image has no tests, pytest or uv download cache.
- A release runs the test suite once (after the Tests workflow) and has five jobs instead of about sixteen.
- `IO_COUNTERS` and `showPage` keep their names with a `# noqa` reason.

## 0.3.26

**pip-audit reads lock files from git links, and the most severe tool findings are kept** ([details](Code-Tools-Lock-Files-and-Complexity))
- A git link's clone and single uploaded code files now keep `uv.lock`, `poetry.lock` and the other
  requirements-type files, so pip-audit audits their pins.
- A tool with more than `CODE_TOOLS_MAX_FINDINGS` findings keeps the most severe ones (radon's rank D
  results were cut before).
- Every rank D function split into helpers; behaviour unchanged.

## 0.3.25

**A new favicon shows at once, and styled Excel and Word reports** ([details](Report-Styling-and-Fresh-Favicon))
- The console and the MCP chat page add the file's version to every asset link
  (`/ui/favicon.png?v=<hash>`), so a changed tab icon, script or style is loaded at once instead of the
  browser's cached copy.
- Excel report: every cell bordered, bold navy borders on headers and the title, coloured severity badges,
  striped rows, and the About the author box (bold green border, photo, clickable links) at the end of the
  Summary sheet and on the About sheet.
- Word report: a bold outer border on every table, striped data tables, and About the author as a framed
  box with the photo beside the name, text and links.

## 0.3.24

**Audit log: report folders you deleted by hand, and cleaner code** ([details](Audit-Deleted-Reports-and-Code-Quality))
- `pentest-audit acknowledge-missing --reports-dir data/reports` (and `--trail code`) records report
  folders you removed yourself in the signed audit chain, so `pentest-audit verify` passes again. A report
  file that was changed is still reported; the command refuses a chain that does not verify or an HMAC chain
  without its key. `--dry-run` lists what it would record.
- Dark and light theme: a moon / sun switch in the console and the MCP chat page (top bar and sign-in
  screen), kept in your browser; without a choice the system setting decides.
- The PDF report keeps "About the author" and the closing note on one page.
- Code quality: the self-scan's low findings are fixed (mypy in the chat page, two bandit notices, and every
  rank D/E function it listed split into smaller ones); behaviour is unchanged.

## 0.3.23

**Accurate findings: only what was observed** ([details](Accurate-Findings))
- Upload forms show their real `accept` attribute, or "accept attribute not set"; a form on an error
  page (e.g. 403) is "form not observed" and is never probed. No more guessed `accept=*`.
- HTTP methods (WSTG-CONF-06): only risky methods (PUT, DELETE, PATCH, TRACE, WebDAV, ...) are a finding;
  a correct `Allow: GET` is not.
- Backend endpoints: unfilled JavaScript templates such as `/api/clicks?${query}` are no longer listed.
- Sign-in window over MCP and A2A: the popup's hand-over option says "through your agent" (there is no
  console), and a skip or hand-over picked there continues the MCP / A2A scan the same way as in the console.

## 0.3.22

**Excel and CSV reports, the logo and About the author** ([details](Excel-CSV-Reports-and-About))
- Every scan also writes `report.xlsx` (Summary, Findings, Sources, About sheets) and `report.csv`, with
  text-only cells (no formulas, formula injection prevented). No new dependency.
- The logo in the HTML report, on the Word cover and in every Word page header; an About the author
  section at the end of every report format.

**The sign-in window never covers the page** ([details](SSO-Sign-In))
- Countdown pill at the bottom, "Still there?" popup docked in a corner with Keep signing in / Hand over
  in the console / Skip signing in; the selected option is applied after 20 seconds.

## 0.3.21

- The version lists in the repository for 0.3.20. Same features as 0.3.20.

## 0.3.20

**The sign-in window brings its browser** ([details](First-Start-Setup-and-About))
- Playwright installed but no browser it can drive (no Edge, Chrome, Brave, Vivaldi, Opera or Chromium,
  nothing downloaded): the first start offers to download Playwright's Chromium.
  `pentest-agent --install-browsers [chromium|firefox|webkit|all]` downloads them at any time; without
  Playwright the start says how to add it (`pip install "pentest-agent[playwright]"`). No Docker needed.
- The PyPI page opens with the same summary as the package (Groq or OpenRouter, authorized targets only),
  a downloads badge and a short author line.

## 0.3.19

**A guided first start, an About page and readable error pages** ([details](First-Start-Setup-and-About))
- First start without a settings file (a new pip install): a short guide creates `.env` (or uses or
  renames another file), asks the LLM provider and key (hidden) and the hosts agents may scan.
  `--env-file NAME` / `SCOPEGUARD_ENV_FILE` for a renamed `.env`, `--setup` to ask again, `--no-setup` to
  never ask; without a terminal it prints the help and starts on the defaults.
- About page in the console and the MCP chat page: the author, his website and GitHub, help wanted, where
  to get help and how to get in touch. The favicon, chat page icon and PDF logo are the author's photo.
- 404 and 403 pages for browsers (console and chat page); APIs keep their JSON errors.
- New extras `pentest-agent[playwright]` (same as `[browser]`) and `pentest-agent[all]`; PyPI links to the
  author's website, GitHub and this wiki.

## 0.3.18

**A page you may not open no longer fails your sign-in** ([details](SSO-Sign-In))
- For any site and any sign-in (SSO, a password, a handed-over session): a page that answers 401/403 with
  the session and without it (an admin area, a members-only or paid page, another account's data) proves
  nothing either way. When another page accepted the session you are signed in, with a note naming that
  page; "the session made no difference there" only when every page checked turns everybody away.
- The sign-in window reads the HTTP status of every page it opens and never takes a page that answered
  401/403 in the window for signed in; it waits for a page your account can open.

## 0.3.17

**A sign-in that guides you, and says when nobody came** ([details](SSO-Sign-In))
- The console's sign-in dialog opens on the way in that fits the site (browser window, user name +
  password, session or JWT) and says why; the token view comes first when the site's API asks for a bearer
  token. A typed user name and password go into the site's own login form; a one-time code afterwards is
  asked for next. Not offered over MCP / A2A (`get_scan.sign_in.views` lists the hand-overs there).
- The sign-in window counts down on every page and shows a "Still there?" popup after a minute without a
  click or key press, and in the last minute.
- A pause nobody answered in time is a **warning** "Sign-in timed out" (`sign_in_result.timed_out`); a skip
  you choose stays a note.
- The window opens in any browser Playwright can drive: installed Edge, Chrome, Brave, Vivaldi, Opera or
  Chromium, else Playwright's Chromium, Firefox or WebKit (`BROWSER_SIGN_IN_BROWSER`).

## 0.3.16

- The version lists in the repository for 0.3.15. Same features as 0.3.15.

## 0.3.15

- Dependency updates: langchain 1.6, langchain-core 1.9, langgraph 1.3, langsmith 0.16.12, fastapi 0.168 and
  others. LangSmith and LangGraph now use `meteorjson` (Trail of Bits, same license) instead of `orjson`.
- The version lists in the repository for 0.3.14. Same features as 0.3.14.

## 0.3.14

**Sign-in results that say what happened** ([details](SSO-Sign-In))
- Signed in in the sign-in window, but the scanner cannot reuse the session: a **warning**, no longer the
  error "SSO login failed". It names the page and the likely reason: the site's bot protection, a sign-in
  kept outside cookies (the window notices token-like browser-storage entries and `Authorization` headers,
  names and hosts only; hand over the bearer token), or a session tied to the browser.
- Every rejected session names the page it came from; a bot-protection 403 and a page that turns away every
  visitor are no longer reported as a rejected session.
- Skipping the sign-in (or a timeout) leaves only a **note**, not a red flag, and no "Authenticated areas ...
  could not be tested" warning.

## 0.3.13

- The version lists in the repository (pyproject, README, LEGAL.md, NOTICE, third-party notices) for 0.3.12.
  Same features as 0.3.12; no code changes.

## 0.3.12

**SSO sign-in** ([details](SSO-Sign-In))
- **Automatic SSO sign-in** through a form-based identity provider with a credential profile
  (`--idp-host`): redirect, login form (also two-step), TOTP, SAML / OIDC relay pages. Consumer identity
  providers (Google, Microsoft, GitHub, ...) are refused.
- **Sign-in window**: the SSO pause opens the login page in Edge, Chrome or Playwright's Chromium and
  captures the session once you are signed in. Console, MCP and A2A. Optional extra `browser`.
- **Session proof**: a login form every visitor sees no longer rejects a session; the page the window
  landed on proves it; an unproven session is a note naming the session cookie to take.
- **Docker**: Playwright's Chromium in the image, `BROWSER_SIGN_IN_FORWARDED_DISPLAY` for a forwarded
  Linux display; the image builds again (the k8s manifests were missing).
- **semgrep** runs on Windows too (its Windows wheel); one "not installed" wording everywhere.
- New optional dependency: `playwright` (extra `browser`).

## 0.3.11

**Security frameworks** ([details](Security-Frameworks))
- Every finding lists the **OWASP ASVS 5.0.0** requirements it fails, and every report has an ASVS coverage
  section per level (L1/L2/L3: in ASVS, checked by this scan, with findings). "Checked" is never a pass.
- A **security framework crosswalk** places each finding in OWASP Top 10:2025, WSTG 4.2, Proactive Controls
  2024, the Cheat Sheet Series ("How to fix" links), NIST SP 800-53 Rev. 5, NIST CSF 2.0 and CIS Controls
  v8.1. Prompt-injection findings add the OWASP LLM Top 10 (LLM01:2025) and AISVS 2.1.3.
- Each report also gets scan-level notes for OWASP SAMM and MASVS, which don't describe single findings.
- Shown in md/html/docx/pdf reports, report.json, MCP / A2A `get_scan` and the console.
- No new dependencies.

## 0.3.10

**PDF report and the pytest check** ([details](PDF-Report-and-Pytest-Check))
- Every scan also writes `report.pdf`: a cover with the ScopeGuard logo, the key facts and a severity
  strip, clickable `[Sn]` citations, a header and "Page X of Y" on every page. It is offered in the console,
  the report viewer, the chat page, MCP / A2A and the WebSocket `complete` message (`report_pdf_url`).
- Every report (PDF, HTML, Word, Markdown) ends with the note "Note: This report was generated by
  ScopeGuard Scanner, created by Priyojit Chakraborty."
- The code SAST step counts the project's pytest tests without running them. No tests gives
  `PYTEST_NO_TESTS` and a red flag; tests without pytest declared give `PYTEST_NOT_DECLARED`.

**Code quality**
- A full `mypy src` against the installed libraries is clean (98 errors fixed, two of them real bugs
  caught on the way).
- No function above radon rank D: the four most complex ones were split into smaller helpers.
- New dependency: `reportlab` (BSD), which brings Pillow (MIT-CMU).

## 0.3.9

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
