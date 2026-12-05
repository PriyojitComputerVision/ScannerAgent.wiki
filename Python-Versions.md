# Supported Python versions

ScopeGuard (`pentest-agent` on PyPI) runs on **Python 3.12, 3.13 and 3.14**
(`requires-python = ">=3.12,<3.15"`).

| Python | Status |
| --- | --- |
| **3.12, 3.13, 3.14** | Supported. Tested in CI on every pull request and before every release. |
| **3.15 and later** | Does not meet the requirements yet. Support is **work in progress** (some dependencies have no wheels for it yet), and **contributions are welcome**: open an issue or a pull request. |
| **3.11 and earlier** | Does not meet the requirements. **Not supported and not accepted for further development.** |

## Check your Python

```bash
scopeguard-pycheck            # pip install
uv run scopeguard-pycheck     # repository checkout
```

It prints whether this Python is supported and exits with **0** when it is, **1** when it is not,
so it can gate a script or CI job.

The same message appears as a warning (on stderr) when `pentest_agent` is imported or the
`scopeguard` command starts on an unsupported version, and `scripts/system_check.py` reports it as
a FAIL. Examples:

```text
WARNING: Python 3.15.0 does not meet the requirements (Python 3.12, 3.13 or 3.14). Support for 3.15
and later is work in progress (some dependencies have no wheels for it yet); contributions are
welcome: https://github.com/PriyojitComputerVision/ScannerAgent/issues. Until then use Python 3.12,
3.13 or 3.14.

WARNING: Python 3.11.9 does not meet the requirements (Python 3.12, 3.13 or 3.14). Python 3.11 and
earlier are not supported and not accepted for further development; use Python 3.12, 3.13 or 3.14.
```

## Install on a supported version

```bash
python3.12 -m venv .venv        # or python3.13 / python3.14
. .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -U pentest-agent
```

Docker and Kubernetes images stay on `python:3.12`.
