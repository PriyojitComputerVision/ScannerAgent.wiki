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

The built-in vulnerable app has 14 planted issues. A planted issue counts as found when a finding on its page carries one of its CWEs; for a missing header, the finding must name it. The same rule applies to every tool.

| Position | Tool | Planted issues found | Findings | LLM calls | Time |
|---|---|---|---|---|---|
| 1 | ScopeGuard 0.3.31, no LLM | **14 / 14** | 94 | 0 | 16 s |
| 1 | ScopeGuard 0.3.31, with LLM (Groq `openai/gpt-oss-20b`, LLM probe plan used) | **14 / 14** | 93 | 5 | 238 s |
| 1 | ScopeGuard 0.3.31, with LLM (OpenRouter free model; its probe plan fell back) | **14 / 14** | 94 | 2 | 18 s |
| 4 | OWASP ZAP baseline | 4 / 14 | 52 | - | 88 s |

- **Recall:** ScopeGuard finds every planted issue in every mode, 3.5× the recall of ZAP's baseline scan.
- **ZAP's baseline is passive.** It missed the injection issues (XSS, SQL injection, open redirect, path traversal), the exposed `.env` file, CORS, the password form over HTTP, DOM XSS, the AWS key in JavaScript and TRACE.
- **The LLM is optional.** The no-LLM mode already reaches full recall. With Groq, the LLM wrote its own probe plan and found the same 14 issues.
- **The free OpenRouter model failed safely.** It refused structured output, so ScopeGuard used its built-in plan.

Still to come: ZAP's full (active) scan of the same app, and every tool on the BenchmarkPython web app. ScopeGuard sends only GET / HEAD / OPTIONS / TRACE by design, and every BenchmarkPython test case is a POST form, so its recall there will be low next to ZAP's active scan.

## No finding caps

The first run showed that the code step's 150-per-tool cap, which kept the most severe first, dropped every low-severity bandit weak-random hit. That took weakrand from 77.8% to 0% and the whole score from 24.6% to 15.5%.

From 0.3.31 there are no finding caps in the code step or in the website JavaScript check. This covers the tools, the rules, PEP 8 style, the archive checks and the locations per rule. The limits on files, bytes, memory and time stay.
