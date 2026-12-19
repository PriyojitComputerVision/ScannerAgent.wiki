# Faster Docker starts and releases, and a smaller image

From **0.3.27**.

## pytest runs once, when the image is built

The container used to run the whole test suite (about 1,700 tests with coverage) on every start, although
the code in an image never changes. Now:

- `docker build` runs pytest in a separate `test` stage, offline with the API keys masked, and stamps
  a SHA-256 of the code it tested (`docker/code_hash.py`: `src/`, `prompts/`, the k8s manifests,
  `pyproject.toml`, `uv.lock` and the golden dataset).
- Docker reuses that layer from its cache while the code and the tests are unchanged, so rebuilding the
  same code does not run pytest again.
- Each start checks the stamp: the same code means the tests are skipped. Other code, for example a
  folder mounted over `/app/src`, stops the container with exit code 3 and a message to rebuild, so
  untested code is never served.

Building also got lighter: 4 pytest workers by default (`--build-arg PYTEST_WORKERS=2` on a PC with little
free RAM), coverage only on request (`--build-arg PYTEST_COV=true`), and the test progress (`[ 42%]`)
shows live with `docker build --progress=plain`. The downloads (Python packages, Chromium and its
system packages) are cached across builds, and a README edit no longer reinstalls them.

## Built and started on GitHub

The **Docker image** workflow runs on pull requests that change the `Dockerfile`, `docker/`,
`pyproject.toml` or `uv.lock` (and by hand from the Actions tab): it builds the image with its tests
inside, starts it once without an LLM and waits until it is healthy. Its layers are kept in the GitHub
Actions cache. From 0.3.28 it also runs on `main` after every merge, and the release waits for it
([Releases wait for the Docker image](Release-After-Docker-Image)).

## A quick health check

The health check probes `/healthz` every 5 seconds while the container starts (`--start-interval`,
Docker 25 and later), so the container is reported healthy as soon as the server answers instead of
after the next 30-second probe.

## A smaller image

- The final image no longer contains `tests/`, pytest or its plugins (`uv sync --no-dev --extra all`;
  the `all` extra keeps PostgreSQL support and the sign-in window's Playwright).
- uv's download cache never lands in a layer (BuildKit cache mounts), which also makes rebuilds faster.

## Fewer checks when a release is published

A merge into `main` used to run the full test suite twice (the Tests workflow, then again inside the
release workflow), plus three separate self-test jobs. Now the release workflow starts only after the
Tests workflow passed for that merge and has five jobs: version, build, one self-test job (the wheel on
Python 3.12, 3.13 and 3.14), the PyPI upload (after your approval) and the tag with the GitHub release.
A manual run or a hand-made release still needs a passed Tests run for that commit.

## Deliberate names, explained

`IO_COUNTERS` (the name of the Windows structure it mirrors) and `showPage` (reportlab calls it by that
name) now carry `# noqa: N801` / `# noqa: N802` with the reason, so a self-scan no longer reports them.
They work unchanged on Windows, Linux and macOS.
