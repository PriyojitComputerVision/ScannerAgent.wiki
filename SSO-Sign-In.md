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

When the scan pauses for SSO, the server opens the login page in a browser window on your computer, always
with a fresh private profile. From 0.3.17 that is any browser Playwright can drive: `BROWSER_SIGN_IN_BROWSER=auto`
tries the installed Edge, Chrome, Brave, Vivaldi, Opera and Chromium, then Playwright's own Chromium, Firefox
and WebKit (Safari's engine); name one (`firefox`, `brave`, ...) or give the full path of a Chromium-based
browser. (Before 0.3.17: Edge or Chrome, else Playwright's Chromium.) Sign in as usual
(SSO, MFA, CAPTCHA). Once the site shows you signed in, its session cookies are captured, the window closes
and the scan continues. Nothing to copy.

- Needs the `browser` extra: `pip install "pentest-agent[browser]"` (and `playwright install chromium` if
  no Chromium-based browser is installed; `playwright install firefox webkit` for those two).
  `BROWSER_SIGN_IN=true` is the default.
- **Countdown and "Still there?"** (from 0.3.17): every page of the window, the identity provider's too, shows
  how long the scan waits. After a minute without a click or key press, and once in the last minute, a popup
  says what happens when the time runs out; at zero it says the scan goes on without signing in, and the
  window closes.
- **Nothing covered, choose what happens** (from 0.3.22): the countdown is a small pill at the bottom that
  fades when the pointer comes near, and the popup is docked in a bottom corner (**Move** puts it on the
  other side), so the sign-in form is never hidden. The popup offers **Keep signing in** (selected),
  **Hand over in the console** (the window closes, the console's sign-in dialog stays open; for MCP and A2A
  scans, from 0.3.23, it reads **Hand over through your agent**: the scan then waits for `submit_sign_in` or the
  A2A `sign_in` reply) and **Skip
  signing in** (the scan goes on unauthenticated, a note in the report). **Continue** applies the
  selection; with no click the selected option is applied after 20 seconds. Only the window's own popup
  can send the choice back; a script on the page cannot.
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

## The sign-in dialog picks the way in (from 0.3.17)

The console's sign-in dialog has three views and opens on the one that fits the site:

| View | Offered when | Opens first when |
| --- | --- | --- |
| Browser window | the sign-in window opened | it opened |
| User name + password | the site has a password login form | no window, and the site signs in with a password form |
| Session or JWT | always (cookie header or bearer token) | the site's API answered 401 `WWW-Authenticate: Bearer` during recon (a window hands over cookies only), or nothing else fits |

The dialog says what it detected and why; the tabs switch views. A user name and password typed there are
filled into the site's own login form by the scanner (field names read from the form, hidden CSRF fields
kept), held only in the encrypted in-memory vault for this scan and never logged. If the site then asks for
a one-time code, the scan pauses once more for it. MCP and A2A never get the password view (the values would
sit in a transcript): `get_scan.sign_in.views` lists the hand-overs that fit there.

## 3. Handing the session over by hand

Where no window can open (a headless server, Docker without a display), sign in in your own browser and paste
the site's session cookie into the console's sign-in dialog (DevTools > Application > Cookies), or use
`submit_sign_in` over MCP / A2A, or a `--session` credential profile.

## How the session is checked

Every session, captured or handed over, is checked on the site with in-scope GET requests only:

- **Rejected:** a redirect to the sign-in page or identity provider, a login form that a visitor without the
  session does not get on the same page, or HTTP 401/403 that a visitor without the session does not get. A
  login form every visitor sees (an admin login in the page footer) no longer counts against you. Every
  rejection names the page it came from.
- **Not the session's fault:** a 401/403 from the site's bot protection (Vercel, Cloudflare) is reported as
  that, with the fix (the owner bypass header, `pentest-auth bypass add`). A page that turns away everybody,
  with or without the session (any page your account may not open: an admin area, a members-only or paid
  page, another account's data), proves nothing either way: from
  0.3.18, when another page accepted the session you are signed in, with a note naming that page; "the
  session made no difference there" only when every page checked turns everybody away. The sign-in window
  no longer counts a page that answers 401/403 in the window itself as signed in.
- **Proven:** a page that needs sign-in opens, the page the window landed on opens with the session while a
  visitor without it is turned away, or the page shows a log out link.
- **Accepted but not proven** (a fully public site): a **note**, not a warning. It says you did sign in,
  which cookie carries the session (set only after sign-in) and which are visitor cookies every visitor gets
  (for example a version cookie). For a manual hand-over copy the session cookie, not the visitor ones.
  Only cookie names are shown, never values.

A sign-in that is waiting for you is shown as status in the console, not as an error.

## Signed in, but the scanner cannot reuse the session (from 0.3.14)

The window hands over the site's cookies only, and the scanner checks them with its own requests. When the
window saw you signed in but those requests are still turned away, that is no longer an error or "SSO login
failed": it is a **warning**, "Sign-in window: you signed in, but the scanner could not reuse that session
(...)", with the page and the likely reason:

- **Bot protection** lets your browser through but challenges the scanner: add the owner bypass header.
- **The sign-in is not in a cookie.** Many GitHub / Google sign-ins through Supabase, Firebase or Auth0 keep
  the token in browser storage and send it from JavaScript. The window notices a token-like storage entry
  (for example `sb-<ref>-auth-token`) or the page sending an `Authorization` header to a host, and says so:
  hand over the bearer token in the sign-in dialog (DevTools > Network, the `Authorization` header of a
  request to the site's API). Only names and hosts are recorded, never values.
- Otherwise the session may be tied to the browser itself; hand over the cookie or bearer token instead.

`sign_in_result.window_signed_in` is `true` for this case, and the extra "Authenticated areas ... could not
be tested" warning is left out (the warning above already says it).

## Skipping the sign-in

Skipping is your choice: it leaves one **note**, "Operator skipped the SSO step; only unauthenticated
coverage runs", listed under Notes, not counted as a red flag, and no "could not be tested" warning.

From 0.3.17 a pause **nobody answered** in time (`AUTH_INPUT_TIMEOUT_SECONDS`, 300) is no longer the same
note: it is a **warning**, "Sign-in timed out: nobody signed in within 5:00 (a sign-in window was open and
said so); the scan continued without signing in, ...", and `sign_in_result.timed_out` is `true`. The console
shows a toast one minute before and when it happens. Only the server can mark a timeout: a client's answer
cannot claim one.
