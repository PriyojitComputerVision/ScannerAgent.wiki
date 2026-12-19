# Releases wait for the Docker image

From **0.3.28**.

## Tests, then the Docker image, then PyPI

A merge into `main` runs one workflow, **Publish to PyPI**, whose jobs call the Tests and Docker image
workflows and then release. Each step starts only when the one before it passed for that merge, and all
of them, PyPI included, are listed on the merge commit from the start:

| Order | Step | What it checks |
|---|---|---|
| 1 | **Tests** | ruff, the full pytest suite and `scopeguard --simulate` on Python 3.12, 3.13 and 3.14, the MCP chatbot's tests, PostgreSQL, the golden dataset |
| 2 | **Docker image** | builds the image (pytest runs inside it), starts it and waits until it is healthy |
| 3 | **Publish to PyPI** | version, wheel and sdist, the wheel's self-test on 3.12, 3.13 and 3.14, upload, tag and GitHub release |

A failed step stops the chain, so no version reaches PyPI without passed tests and a working image.
The jobs appear as "Publish to PyPI / Tests / ...", "Publish to PyPI / Docker image / ..." and so on in
the merge commit's checks (the tick next to the commit) and in the Actions tab. A manual **Run workflow**
or a hand-made GitHub release runs the same chain. Merges that change only workflows, docs or tests run Tests and the Docker image but publish
nothing.

## Only code on main

In the next release, **0.3.30**.

The first job, **Code is on main**, checks that the commit is on `main` before anything else runs. A
**Run workflow** started on another branch, or a GitHub release whose tag points at a commit outside
`main`, stops there: no tests, image build or upload run its code. The check reads git history only and
checks none of the commit's files out. Every later job checks out the event's own commit, never one
handed over by another job (GitHub code scanning: actions/cache-poisoning/poisonable-step).

## Tests inside the image

The image holds `src/`, `tests/`, `scripts/`, `prompts/`, the k8s manifests and the golden dataset, not
`docs/`, `chatbots/`, the `Dockerfile` or `.github/`. The few tests that read those files are marked
`repo_files` and skipped inside the image (`pytest -m "not repo_files"`); the Tests workflow still runs
them on every pull request.

## A version bump keeps the build cache

Every release changes the version in `pyproject.toml` and `uv.lock`. The dependency and Chromium layers
are now keyed on copies of those two files with the project's own version blanked, so a release reuses
them and only a real dependency change downloads them again. A problem uploading the GitHub Actions
cache never fails the check.

## The agent skill

The `scopeguard-scan` skill now tells agents that lock files are read from zip uploads, code files and git
links alike, that a tool's "(the N most severe kept)" means the rest were not listed, that a
`# noqa: CODE` line is not reported for that code, and how a Docker start reports its test stamp.
