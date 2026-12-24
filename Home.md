Welcome to the ScannerAgent wiki!

Latest release: **0.3.31** (`pip install -U pentest-agent`). What changed: [Releases](Releases).

## Pages

- [PDF reports without Pillow](PDF-Without-Pillow): the PDF report is written by ScopeGuard's own standard-library writer, so reportlab and Pillow are gone (and Pillow's unpatched ImageMath advisory with them); about 5 times faster for large reports (in the next release, 0.3.32)
- [OpenRouter model switching](OpenRouter-Model-Switching): the next model of `OPENROUTER_FALLBACK_MODELS` takes over when one fails upstream, for the console, MCP and A2A; planner accepts plain JSON (Pydantic v2) (from 0.3.31)
- [Benchmarks](Benchmark): ScopeGuard against Bandit, Bearer, Semgrep and OWASP ZAP on OWASP BenchmarkPython and two website targets; scorecard, Excel workbook, runs in Docker; no finding caps (from 0.3.31)
- [New version notice](New-Version-Notice): a framed box in the terminal when PyPI has a newer release, with the Python versions it runs on; once a day, anonymous, silent offline; MCP `scan_policy.version` (from 0.3.29)
- [Releases wait for the Docker image](Release-After-Docker-Image): main runs Tests, then the Docker image, then PyPI; in-image tests skip repo-only files; a version bump keeps the build cache (from 0.3.28)
- [Faster Docker starts and releases](Faster-Docker-and-Releases): pytest once at image build, a quick health check, a smaller image, five release jobs instead of about sixteen (from 0.3.27)
- [Code tools: lock files and the most severe findings](Code-Tools-Lock-Files-and-Complexity): pip-audit reads lock files from git links and code files, the per-tool cap keeps the most severe findings, no rank D function left (from 0.3.26)
- [Report styling and a fresh favicon](Report-Styling-and-Fresh-Favicon): asset links carry the file's version so a new tab icon shows at once, bordered and coloured Excel and Word reports with the About the author box and photo (from 0.3.25)
- [Audit log: deleted reports and code quality](Audit-Deleted-Reports-and-Code-Quality): record report folders you deleted by hand so `pentest-audit verify` passes again, a dark / light theme switch in the console and chat page, PDF About section and note on one page, the self-scan's low findings fixed (from 0.3.24)
- [Accurate findings: only what was observed](Accurate-Findings): upload forms with their real `accept` or "form not observed", WSTG-CONF-06 flags only risky HTTP methods, no unfilled JavaScript templates in the endpoint list (from 0.3.23)
- [Excel and CSV reports, the logo and About the author](Excel-CSV-Reports-and-About): `report.xlsx` and `report.csv` next to the other reports, text-only cells, the logo in HTML / Word / PDF and the About the author section in every format (from 0.3.22)
- [First start, the About page and the 404 / 403 pages](First-Start-Setup-and-About): the setup guide a new install gets (settings file, LLM key, scan hosts, a renamed `.env`), the extras, the About page with the author and how to help, and the error pages (from 0.3.19; the browser download for the sign-in window from 0.3.20)
- [SSO sign-in: automatic login, the sign-in window and session proof](SSO-Sign-In): sign in through a form-based identity provider automatically, or in a browser window the scan opens (console, MCP, A2A, Docker), and how the session is proven (from 0.3.12; reuse warnings and skip notes from 0.3.14; detected way in, window countdown, any browser and the timeout warning from 0.3.17; a popup that never covers the page, with keep / console / skip, from 0.3.22; pages your account may not open no longer fail the sign-in from 0.3.18)
- [Security frameworks: OWASP ASVS 5.0 and the crosswalk](Security-Frameworks): ASVS requirements and coverage per level, plus OWASP Top 10:2025, WSTG, Proactive Controls, cheat sheets, NIST, CIS, LLM Top 10 / AISVS per finding, SAMM and MASVS notes (from 0.3.11)
- [PDF report and the pytest check](PDF-Report-and-Pytest-Check): the PDF report with the ScopeGuard logo, the author note in every report, and the code step's check for missing pytest tests (from 0.3.10)
- [Code scanning and security hardening](Code-Scanning-and-Security-Hardening): the rules that keep CodeQL and secret-scanning alerts fixed
- [Checkpoint storage: PostgreSQL, SQLite or memory](Checkpoint-Storage): where scans are saved for pause, resume and crash recovery, and how to use PostgreSQL
- [User accounts and your own LLM key](User-Accounts-and-Own-LLM-Key): sign-in and approval, MFA, the first admin, your profile, My key (no daily scan limit) or System LLM, chat page scans on your key (from 0.3.8)
- [MCP chatbot: status light, tool switches and chat while MCP is down](MCP-Chatbot): what the chat page does while the scanner starts, how to switch tools off, and why scan requests wait for a green light
- [Kubernetes sandbox: start and stop](Kubernetes-Sandbox-Lifecycle): what the server does with the local kind cluster at start and at Ctrl+C, and the two problems it repairs on its own
- [Supported Python versions](Python-Versions): 3.12 to 3.14 supported, 3.15+ work in progress, `scopeguard-pycheck`
- [Releases](Releases): what each version added, newest first

## About the author

ScopeGuard is written and maintained by **Priyojit Chakraborty**:
[website](https://priyojit-chakraborty-ai-engineer.onrender.com) ·
[GitHub](https://github.com/PriyojitComputerVision). Contributions are welcome; questions and bugs go to
[GitHub issues](https://github.com/PriyojitComputerVision/ScannerAgent/issues).
