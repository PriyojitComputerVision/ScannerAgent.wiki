# SSO sign-in: automatic login, the sign-in window and session proof

From **0.3.12** (`pip install -U pentest-agent`).

When a site signs in through an identity provider (SSO), a scan can now sign in three ways. It takes the
first one that is available.

## 1. Automatic sign-in through a form-based identity provider

Store a credential profile that names the identity provider's host:

```bash
scopeguard-mcp credentials add mysite --target app.example.com --login-url https://app.example.com/login \
    --username alice --idp-host login.example.org [--totp]
```

The scan follows the redirect to the identity provider, fills in its HTML login form (also the two-step
"user name first" kind), submits a TOTP code when one is asked for, passes on the SAML / OIDC relay pages
and comes back to the site signed in. Only the site's own cookies are kept.

- Requests go only to the scan's scope and the named identity provider hosts; the identity provider must
  use https, and a password is never sent in a GET form or over plain http to an https site.
- Consumer identity providers (Google, Microsoft, GitHub, Apple, Facebook, GitLab) are refused: their
  sign-in needs JavaScript and their terms forbid automation. Use the sign-in window for them.
- If it does not work, the report says why ("Automatic SSO sign-in did not work: ...") and the scan pauses
  for you as before.

## 2. The sign-in window

When the scan pauses for SSO, the server opens the login page in a browser window on your computer: the
installed Edge or Chrome, else Playwright's Chromium, always with a fresh private profile. Sign in as usual
(SSO, MFA, CAPTCHA). Once the site shows you signed in, its session cookies are captured, the window closes
and the scan continues. Nothing to copy.

- Needs the `browser` extra: `pip install "pentest-agent[browser]"` (and `playwright install chromium` if
  neither Edge nor Chrome is installed). `BROWSER_SIGN_IN=true` is the default.
- Works for the console, MCP and A2A scans. An A2A task stays "working" while the window is open and asks
  for input only if the window could not be used.
- Only when the server runs on your machine (loopback). Linux needs a desktop session (`DISPLAY` /
  `WAYLAND_DISPLAY`; over SSH `ssh -X`).
- **Docker** (Linux desktop host): the image ships Playwright's Chromium. Forward your display and say it is
  yours:

```bash
xhost +local:
docker run --rm -p 8765:8765 --env-file .env -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix --ipc=host \
  -e BROWSER_SIGN_IN_FORWARDED_DISPLAY=true pentest-agent
xhost -local:
```

Never set `BROWSER_SIGN_IN_FORWARDED_DISPLAY` on a shared server: the window would open on its screen.

## 3. Handing the session over by hand

Where no window can open (a headless server, Docker without a display), sign in in your own browser and paste
the site's session cookie into the console's sign-in dialog (DevTools > Application > Cookies), or use
`submit_sign_in` over MCP / A2A, or a `--session` credential profile.

## How the session is checked

Every session, captured or handed over, is checked on the site with in-scope GET requests only:

- **Rejected:** HTTP 401/403, a redirect to the sign-in page or identity provider, or a login form that a
  visitor without the session does not get on the same page. A login form every visitor sees (an admin login
  in the page footer) no longer counts against you.
- **Proven:** a page that needs sign-in opens, the page the window landed on opens with the session while a
  visitor without it is turned away, or the page shows a log out link.
- **Accepted but not proven** (a fully public site): a **note**, not a warning. It says you did sign in,
  which cookie carries the session (set only after sign-in) and which are visitor cookies every visitor gets
  (for example a version cookie). For a manual hand-over copy the session cookie, not the visitor ones.
  Only cookie names are shown, never values.

A sign-in that is waiting for you is shown as status in the console, not as an error.
