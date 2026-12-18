# Audit log: deleted reports, light theme and code quality

In the next release, **0.3.24**.

## Report folders you deleted by hand

Every scan's audit record holds the SHA-256 of each report file, so `pentest-audit verify --reports-dir`
notices a report that was changed or removed. Report retention records its deletions first, so those pass.
A folder you deleted yourself, for example to clear old results, made `verify` fail:

```
TAMPERED: record 270: report file simulated-20261203144928/report.docx is missing (+52 more)
```

Record those deletions in the chain:

```bash
pentest-audit acknowledge-missing --reports-dir data/reports --dry-run   # what would be recorded
pentest-audit acknowledge-missing --reports-dir data/reports             # the scan trail
pentest-audit --trail code acknowledge-missing --reports-dir data/reports  # the code trail
pentest-audit verify --reports-dir data/reports                           # OK: chain intact
```

Each folder gets one `report.deleted` record (reason "removed outside ScopeGuard", the hashes the chain
already held), signed like every other record. So the audit still shows that the files are gone, who
recorded it and when. What stays a problem:

- a report file that was **changed** (its hash differs): never acknowledged;
- a chain that does not verify on its own (edited, reordered or missing records): the command refuses;
- an HMAC-signed chain without `AUDIT_HMAC_KEY`: the command refuses, so nobody without the key can add records.

When `verify` finds missing files it prints the command to run.

## Dark and light theme

The console and the MCP chat page have a moon / sun button in the top bar (and on the sign-in screen)
that switches between the dark and the light theme. The choice is kept in your browser; until you pick
one, the page follows your system setting (and changes with it).

## PDF report

"About the author" and the closing note are kept on one page, so the note never ends up alone on the
last page.

## Code quality

A self-scan with the code SAST step's tools now has no low findings in ruff, mypy, bandit or radon:
mypy in the MCP chat page, two bandit notices (a cheat sheet title and an XML escape) and every rank D/E
function it listed, split into smaller helpers. Behaviour is unchanged.
