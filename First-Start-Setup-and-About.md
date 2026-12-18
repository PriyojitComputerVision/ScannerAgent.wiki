# First start, the About page and the 404 / 403 pages

From 0.3.19.

## The setup guide on first start

A new install (`pip install pentest-agent` in a new folder) has no settings file yet. Started in a
terminal, `pentest-agent` (and `scopeguard-demo`) then asks before anything else:

```text
[setup] No settings file (.env) in /home/you/scopeguard.
  1 = create it here (recommended: a few questions, then the console starts)
  2 = use another file name or path (an existing renamed .env, or a new file there)
  3 = continue without a settings file (defaults: no LLM key, console on 127.0.0.1:8765)
  4 = show help and stop
  Your choice [1]: 1

The details (Enter keeps the default in [brackets]):
  LLM provider: groq, openrouter or none (no LLM: built-in fallbacks) [groq]: groq
  GROQ_API_KEY: get one at https://console.groq.com/keys. Typing is hidden; Enter skips (add it later with --setup).
  GROQ_API_KEY:
  Hosts agents may scan over MCP / A2A, comma-separated (e.g. localhost:3000; Enter: only the built-in demo target):
  saved to /home/you/scopeguard/.env: LLM_PROVIDER=groq, GROQ_API_KEY=(set), LLM_ENABLED=true
```

Then the usual first start follows (the first admin account, the console).

- Only `KEY=value` lines are written (owner-only file on Linux / macOS). The key is never printed.
- **A renamed settings file:** `pentest-agent --env-file prod.env`, or `SCOPEGUARD_ENV_FILE=prod.env` in
  the environment. When that file does not exist but `.env` does, the guide offers to rename `.env` to
  it, copy it, or start a new file.
- `pentest-agent --setup` asks the questions again for an existing file and keeps its other lines.
- `--no-setup` never asks. Without a terminal (Docker, a service) the help is printed and the server
  starts on the defaults: nothing waits for input.

## The sign-in window's browser (from 0.3.20)

pip cannot download a browser while it installs a package, so the first start takes care of it:

- Playwright missing: the start says so once, with the command `pip install "pentest-agent[playwright]"`.
- Playwright installed but no browser it can drive (no Edge, Chrome, Brave, Vivaldi, Opera or Chromium,
  nothing Playwright downloaded): in a terminal it asks
  `Download Playwright's Chromium now (about 150 MB)? y/n` and runs `python -m playwright install chromium`.
  Without a terminal it prints that command instead. An installed Edge or Chrome needs nothing.
- `pentest-agent --install-browsers` downloads Chromium at any time (`firefox`, `webkit`, or `all` for
  all three). A failed download never stops the start.
- No Docker needed: the window opens on your own desktop (Windows, macOS, a Linux desktop session).

## Extras

| Extra | Installs |
| --- | --- |
| `pentest-agent[browser]` or `pentest-agent[playwright]` | Playwright, for the sign-in window ([SSO sign-in](SSO-Sign-In)) |
| `pentest-agent[postgres]` | PostgreSQL stores ([Checkpoint storage](Checkpoint-Storage)) |
| `pentest-agent[all]` | both |

## The About page

The console and the MCP chat page have an **About** button (top bar, and on the sign-in screen):
the author's photo, his website and GitHub, the PyPI page, what help is wanted (contributions welcome),
where to get help (README, pip guide, this wiki, GitHub issues, SECURITY.md for private reports) and how
to get in touch. The favicon, the chat page's icon and the PDF report's logo are the author's photo.

## 404 and 403 pages

A browser that opens a missing page or report gets a **404 Page not found** page; one that is not signed
in, whose sign-in expired or whose account may not open the page gets **403 No access**. Both keep the
original status code, link back to the console (the chat page's say "Back to the chat") and never repeat
the address. API calls and the page's own requests keep their JSON errors. A signed-out browser sees the
403 page for an unknown address too: the sign-in check comes first, so nothing tells which addresses exist.
