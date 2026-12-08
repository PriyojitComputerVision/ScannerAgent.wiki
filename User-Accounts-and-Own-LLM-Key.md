# User accounts and your own LLM key

From **0.3.8** (`pip install -U pentest-agent`), the scanner has user
accounts. Each user can bring their own Groq or OpenRouter key. With their own key, they scan
without a daily limit.

## Sign in, sign up, approval

With `ACCOUNTS_ENABLED=true`, the console (`pentest-agent`, `http://127.0.0.1:8765/`) opens on the
**sign-in / create account** screen. The MCP chat page has the same two tabs (see
[MCP Chatbot](MCP-Chatbot)); an account asked for there is marked as coming from the chat page.

- **New accounts:** they wait as *pending* until an admin approves them with a role. The admins get
  an e-mail if SMTP is set, and the console's **Admin** button shows a count.
- **Signing in:** use your user name or e-mail plus your password, then a 6-digit code if MFA is on.
- **MFA:** turn it on in your profile. Scan the QR code with an authenticator app, then confirm one
  code. You get recovery codes for when the app is lost, stored only as salted scrypt hashes (from
  0.3.9; codes made with 0.3.8 no longer work, make new ones in your profile).
- **Roles:**
  - `scanner`: console scans.
  - `mcp_user`: also the MCP chat page and MCP / A2A clients.
  - `admin`: everything, including the admin panel.

### The first admin

A new install has no admin, so nobody could approve anyone. On its first start, `pentest-agent`
asks for one in the terminal: user name, optional e-mail, and the password twice.

```bash
pentest-agent                                    # asks for the first admin on the first start
pentest-auth users create-admin                  # add another admin later (at most ACCOUNTS_MAX_ADMINS, default 3)
pentest-auth users create-admin alice --password-env MY_ADMIN_PW   # scripted: password from a variable
```

Without a terminal (a service, Docker), set `SCOPEGUARD_ADMIN_USERNAME` and
`SCOPEGUARD_ADMIN_PASSWORD` (optional `SCOPEGUARD_ADMIN_EMAIL`) in the environment for the first
start. The password is never shown, logged or passed as an argument; only its scrypt hash is stored.

## Your profile (the person icon)

Click the **person icon** next to your name, in the console's header or on the MCP chat page. It
shows today's allowances, your LLM key and your **LLM source**. It works on phones too.

### My LLM key

1. Pick the provider (**Groq** or **OpenRouter**) and enter a model id, e.g. `openai/gpt-oss-20b`.
2. Paste your API key and click **Test key and model**. The scanner checks that the provider accepts
   the key, that the model is available to it, and that one tiny call answers.
3. **Save and use** works only after a passing test of exactly those inputs. The key is stored
   AES-GCM encrypted and never shown again; you see only a hint like `gsk_…1a2b`.

### LLM source: my key or the system LLM

| Source | Your scans use | Daily scan limit |
| --- | --- | --- |
| **My key** | your own provider, model and key | **none** (your provider's own limits apply; its 429s are handled) |
| **System LLM** | the server's LLM | the normal daily allowances (`ACCOUNTS_DAILY_SCANS`, `ACCOUNTS_DAILY_MCP_SCANS`) |

- Switching back to **System LLM** finds today's count where it was. Scans on your own key never
  use up the system allowance; your profile counts them separately ("N on my key today, no limit").
- **Each scan keeps the source it started with.** A switch applies to your next scan.
- A scan started on your key keeps using it even if you switch to System LLM meanwhile.
- If you delete the key during a scan, that scan finishes without an LLM. It never moves to the
  server's LLM.
- The source covers every entry point: console scans, MCP / A2A client scans, and scans you approve
  on the MCP chat page.
- Chat messages on the chat page use the chat's own LLM and keep their daily allowance
  (`ACCOUNTS_DAILY_MCP_MESSAGES`).
- An admin can switch own keys off for all users (Admin › Settings › LLM for user accounts: *No LLM
  for all*). Then saved keys are not used.

## Where it is stored

Key, model, provider and source are **one row per account** in the table `sg_llm_keys`:

| Column | Meaning |
| --- | --- |
| `provider`, `model` | your choice |
| `key_sealed`, `key_hint` | the encrypted key and its visible hint |
| `enabled` | 1 = LLM source **My key**, 0 = **System LLM** |
| `set_via` | where the key or source was last set: `scanner` (console), `mcp` (chat page) or `a2a` |

The table lives in PostgreSQL with `ACCOUNTS_BACKEND=postgres` (for example Neon), otherwise in the
local SQLite file. On PostgreSQL every account table is locked away from the Data API roles
(row-level security on, no grants).

## Scans from the MCP chat page on your key

The chat page's scans are started by the chatbot, a built-in client of the scanner. So that they
still use **your** key, the page uses a one-time pass:

```mermaid
sequenceDiagram
    participant You as You (chat page)
    participant Page as Page server
    participant Bot as Chatbot
    participant Scanner
    You->>Page: approve the scan
    Page->>Scanner: llm-delegation (your account, source = My key)
    Scanner-->>Page: single-use token (10 min, never the key)
    Page->>Bot: approval + token
    Bot->>Scanner: start_scan(..., llm_delegation)
    Scanner->>Scanner: redeem once, count against you (no limit), use your key
```

- **Who sets it:** the token is added to the start call by the chatbot. The model never sees it, and
  a value the model writes is dropped. The browser cannot set it either.
- **How it is kept:** the scanner keeps only its SHA-256 hash, in memory. It works once, expires
  after 10 minutes, and only a built-in client may redeem it, never a user's own token.
- **A restart:** restarting the scanner voids unused tokens. Approve the scan again.
- **With System LLM:** chat scans use the daily MCP scan allowance as before.

## For agents: `scan_policy.my_llm`

MCP and A2A callers with a user account's token see their source in `scan_policy`:

```json
"my_llm": {"source": "own", "uses": "own", "provider": "groq", "model": "openai/gpt-oss-20b",
           "key_hint": "gsk_...1a2b", "daily_scan_allowance": false,
           "how": "Your scans use your own LLM key: no daily scan allowance ...",
           "switch": "profile only (console person icon or the MCP chat page's profile)"}
```

Only the user changes it, in their profile. Agents leave the start tools' `llm_delegation` empty.

## Pages crawled: only real pages

From 0.3.8, **pages crawled** counts only real pages: answers with a 2xx status that are
not a bot-protection challenge. If recon finds 10 pages, the console, the report and `get_scan`
show 10, not the cap.

`MAX_CRAWL_PAGES` (default 60) is recon's request budget. A redirect, a 404 or an API answer for a
path named in the site's scripts costs a request, but it is not a page.
