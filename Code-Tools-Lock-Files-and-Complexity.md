# Code tools: lock files, the most severe findings, and simpler code

In the next release, **0.3.26**.

A self-scan of ScopeGuard's own repository (scope `code`, git link) showed two problems in the code SAST
step. Both are fixed.

## pip-audit now sees lock files from every source

pip-audit audits only exactly pinned versions, and lock files (`uv.lock`, `poetry.lock`, `pdm.lock`,
`Pipfile.lock`, `pylock*.toml`) are where most projects pin them. Before 0.3.26:

- a **git link** was packed with only the files the analyser reads as text, so `uv.lock` and the other
  lock files never reached pip-audit ("no pinned versions");
- **single code files** (`POST /api/uploads/files`, MCP `upload_code(files=...)`) refused them by name.

Now the clone's packing and the file-name check also keep every requirements-type file that
`scopeguard/deps.py` knows. Zip uploads already kept them. Nothing else changes: lock files are still read
only for pip-audit, never analysed as code.

## The per-tool cap keeps the most severe findings

Each tool lists at most `CODE_TOOLS_MAX_FINDINGS` (150) findings; the rest are counted. The cap used to keep
the first 150 in file order, so radon's 150 rank C results pushed the rank D ones (severity low) out of the
report. The findings are now sorted most severe first before the cap, and the tool's detail says
"(the 150 most severe kept)".

## No rank D function left

Every function of radon rank D or worse in the scanner, the chatbot, the scripts and the tests was split
into small helpers, for example:

- the sandboxed engine's request (`_request_headers`, `_read_body`) and crawl (`_get_page`, `_read_page`);
- the Kubernetes Job run (`_wait_for_pod`, `_wait_for_end`) and sandbox bring-up (`_bring_kind_up`,
  `_ensure_namespace`, `_readiness`);
- the upload worker, the CLI, the JS SAST step, sign-in detection and flow, the golden eval and the report
  writers.

Behaviour is unchanged; the whole test suite, the `--simulate` self-test and the golden check pass.
`uv run radon cc -s -n D src chatbots scripts tests` now prints nothing.
