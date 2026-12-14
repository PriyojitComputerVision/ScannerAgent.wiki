# Security frameworks: OWASP ASVS 5.0 and the crosswalk

From **0.3.11** (`pip install -U pentest-agent`).

Every finding now says which requirements and controls it touches in the frameworks a security team already
uses. Everything is computed from fixed tables, without an LLM, so the same scan always gets the same mapping.

## OWASP ASVS 5.0.0

The [Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
has 345 requirements on three levels (L1 70, L2 183, L3 92).

- **Each finding** lists the ASVS requirement ids it fails, for example `V3.4.3 (L2)` for a missing
  Content-Security-Policy. The mapping tries, in order:
  1. the rule id (`JS_EVAL` maps to V1.3.2);
  2. the title, for website checks;
  3. the CWE, for code tools such as bandit, semgrep and CodeQL.

  A finding no requirement covers (PEP 8 style, container settings) maps to none.
- **Each scan** gets an **ASVS coverage** section. For each level it shows the requirements in ASVS, how many
  this scan checked and how many have findings, then one row per checked requirement.
- **It stays honest about coverage:**
  - "Checked, nothing found" is not a pass.
  - Active checks count only on the profiles that run them, so the `quick` profile checks fewer requirements.
  - HSTS counts only for https targets.
  - Code rules count only when the code SAST step ran.
  - Most of ASVS (documentation, business logic, sign-in flows) always needs a human, and the report says how
    many requirements that is.

  The scanner never says an app "meets L1".

## The framework crosswalk

Starting from each finding's ASVS ids and its CWE, ScopeGuard also places it in:

| Framework | What it tells you |
|---|---|
| OWASP Top 10:2025 | the risk category (from OWASP's official CWE list per category) |
| OWASP WSTG 4.2 | the manual test that confirms the finding |
| OWASP Proactive Controls 2024 | the control that prevents it |
| OWASP Cheat Sheet Series | how to build the fix ("How to fix" links in every report) |
| NIST SP 800-53 Rev. 5 | the security control it affects |
| NIST CSF 2.0 | the CSF category |
| CIS Controls v8.1 | the CIS control |
| OWASP LLM Top 10 2025 and AISVS 1.01 | prompt-injection findings only (LLM01:2025, AISVS 2.1.3) |

**OWASP SAMM** (rates how an organisation builds software) and **OWASP MASVS** (mobile apps, which are not
scanned) do not describe single findings. Each report instead adds a short note for each. It says what the
scan is evidence for: SAMM Security Testing, NIST RA-5, CIS Controls 7 and 16. It also says which backend
findings apply to your mobile apps.

These ids name the control a finding affects. They do not show that any control is met. The scanner does not
test your application's own LLM features (prompts, tools, RAG), and an automated scan is not a penetration test.

## Where you see it

- **Reports** (md, html, docx, pdf): an *OWASP ASVS 5.0.0 coverage* section and a *Security framework
  crosswalk* section. On each finding: an "OWASP ASVS" row, a "Frameworks:" line and "How to fix" cheat
  sheet links.
- **report.json:** `asvs` and `frameworks`, on every finding and for the whole scan.
- **MCP / A2A `get_scan`:** `asvs` (counts per level) and `frameworks` (`with_findings`, `context`), plus both
  fields on every finding.
- **Console:** an ASVS badge on each finding card, and "OWASP ASVS 5.0" and "Frameworks" rows in its details
  (both searchable).

## Using it

1. Pick an ASVS level (L1 for most apps, L2 for apps with sensitive data).
2. Scan the website and the code (`scan_scope` `website_and_code`).
3. Group the fixes by ASVS requirement or by Top 10 category. One requirement is often one fix.
4. Confirm each finding with its WSTG tests and fix it with its cheat sheet.
5. Scan again, then review by hand the requirements the scan cannot check.

Guides in the repository: [docs/ASVS.md](https://github.com/PriyojitComputerVision/ScannerAgent/blob/main/docs/ASVS.md)
and [docs/FRAMEWORKS.md](https://github.com/PriyojitComputerVision/ScannerAgent/blob/main/docs/FRAMEWORKS.md). The
full mapping tables are generated into
[docs/SECURITY_CHECKS.md](https://github.com/PriyojitComputerVision/ScannerAgent/blob/main/docs/SECURITY_CHECKS.md).

## Data and licenses

Only ids, short names and links are used. The one-line summaries and the mapping itself are ScopeGuard's
own. The OWASP projects are CC BY-SA 4.0, and NIST publications are U.S. government works. For CIS Controls,
only control numbers and titles are used (CC BY-NC-ND 4.0). Details are in `THIRD_PARTY_NOTICES.md`.
