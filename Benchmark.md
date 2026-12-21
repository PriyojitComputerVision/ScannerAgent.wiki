# Benchmarks

In the next release, **0.3.31**.

`scripts/benchmark.py` scores ScopeGuard on suites whose answers are known, and ranks it against other tools that ran on the same files and the same websites. Each run writes:

- a scorecard (`scorecard.md`);
- an Excel workbook (`benchmark.xlsx`);
- the raw JSON of every run.

The latest results are in the repository at `docs/benchmark/benchmark.xlsx` and in the README's "Benchmark results" section. Method and pitfalls: `docs/BENCHMARK.md`.

```bash
uv run python scripts/benchmark.py fetch      # OWASP BenchmarkPython, pinned, into data/benchmarks/
uv run python scripts/benchmark.py docker     # everything in Docker; --llm off|on|both
uv run pytest tests/test_benchmark.py --benchmark   # the code benchmark as a test
```

## Source code (SAST): OWASP BenchmarkPython v0.1

The suite has 1230 Flask test cases, each a real issue or a false positive, with a CWE.

- **Score = true-positive rate − false-positive rate**, averaged over the 14 categories: 0% is guessing, 100% is perfect.
- **Relaxed** also counts a CWE of the same weakness family; **strict** needs the exact CWE.

| Position | Tool | Score (relaxed) | Score (strict) | TPR | FPR |
|---|---|---|---|---|---|
| **1** | **ScopeGuard 0.3.31** (rules + the code tools it runs) | **24.6%** | **21.2%** | 55.6% | 30.9% |
| 2 | Bandit 1.9.4 | 16.5% | 9.3% | 32.1% | 15.7% |
| 3 | Bearer (latest, Docker) | 10.9% | 10.9% | 12.3% | 1.4% |
| 4 | Semgrep `p/python` (Docker) | 4.6% | −0.8% | 13.1% | 8.5% |

ScopeGuard is ahead by 8.1 points (1.5×) of Bandit, 13.7 points (2.3×) of Bearer and 20.0 points (5.3×) of Semgrep. It is the only tool that scores on insecure cookies (100%) and weak random (77.8%), and it leads on deserialization (66.7% against 52.8%). No tool scores on path traversal, XSS, XPath, LDAP, redirect or trust boundary: those need taint analysis.

The published results that ship with the suite (Bandit 1.8.6, Bearer 1.51.1) are not ranked. They were made on an older version of the test files: only 3.9% and 31.4% of their hits match today's files.

## Website (DAST)

### The built-in vulnerable app

It has 14 planted issues. A planted issue counts as found when a finding on its page carries one of its CWEs; for a missing header, the finding must name it. The same rule applies to every tool. Every tool ran in Docker, on one private network.

| Position | Tool | Planted issues found | Findings | LLM calls | Time |
|---|---|---|---|---|---|
| 1 | ScopeGuard 0.3.31, no LLM | **14 / 14** | 94 | 0 | 14 s |
| 1 | ScopeGuard 0.3.31, with LLM (OpenRouter, switched to a fallback model; LLM probe plan used) | **14 / 14** | 90 | 2 | 80 s |
| 3 | OWASP ZAP baseline | 4 / 14 | 51 | - | 62 s |

- **Recall:** ScopeGuard finds every planted issue with or without the LLM, 3.5× the recall of ZAP's baseline scan. An earlier run with Groq (`openai/gpt-oss-20b`) found the same 14.
- **ZAP's baseline is passive.** It missed the injection issues (XSS, SQL injection, open redirect, path traversal), the exposed `.env` file, CORS, the password form over HTTP, DOM XSS, the AWS key in JavaScript and TRACE.
- **ZAP's full (active) scan could not be measured.** On a 7.5 GB machine it took all of Docker Desktop's memory three times, even capped at 2 GB. Run it on a bigger machine with `--zap baseline,full`.
- **The LLM run used its own plan.** The free OpenRouter model failed upstream, and ScopeGuard switched to the next fallback model on its own ([[OpenRouter Model Switching|OpenRouter-Model-Switching]]).

### The BenchmarkPython web app

The same 1230 test cases, served by the suite's own Flask app. Score = TPR − FPR over the test URLs.

| Position | Tool | Score | Findings | Time |
|---|---|---|---|---|
| 1 | OWASP ZAP baseline | 2.2% | 139 | 116 s |
| 2 | ScopeGuard 0.3.31, with LLM | 1.2% | 7998 | 395 s |
| 2 | ScopeGuard 0.3.31, no LLM | 1.2% | 7991 | 261 s |

- **Every test case here is a POST form**, and ScopeGuard sends only GET / HEAD / OPTIONS / TRACE by design, so no GET-only scanner scores well.
- **Different categories:** ScopeGuard finds 4 insecure cookies; ZAP finds 4 of 13 open redirects. ScopeGuard's open-redirect probe only tries parameters with redirect-like names, and every parameter here is named `BenchmarkTestNNNNN`.
- **Findings per page:** most of ScopeGuard's are the six missing headers on each of the 1244 pages; ZAP reports each header once.

### Fixed by this benchmark (0.3.31)

- **Probes on a target URL with a path.** With `/benchmark/Index.html` as the target, every probe went to `/benchmark/Index.html/benchmark/...` and missed. Probe paths are now absolute on the target's origin.
- **Word reports with thousands of findings.** About 10 minutes for 8000 findings (quadratic); now about 2 minutes, with the same document.

Published ZAP results exist only for the Java OWASP Benchmark, with another metric, so they are not compared here.

## No finding caps

The first run showed that the code step's 150-per-tool cap, which kept the most severe first, dropped every low-severity bandit weak-random hit. That took weakrand from 77.8% to 0% and the whole score from 24.6% to 15.5%.

From 0.3.31 there are no finding caps in the code step or in the website JavaScript check. This covers the tools, the rules, PEP 8 style, the archive checks and the locations per rule. The limits on files, bytes, memory and time stay.
