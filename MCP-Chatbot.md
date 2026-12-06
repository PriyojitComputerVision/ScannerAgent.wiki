# MCP chatbot: status light, tool switches and chat while MCP is down

The MCP chatbot (`chatbots/`) is a chat page for the scanner. You ask in plain words, the chatbot
calls the scanner's MCP tools, and you approve every scan in a card before anything is sent. This
page describes how the chatbot behaves while the scanner is starting, stopped or partly down
(from **0.3.6**, PyPI `pentest-agent`; the *reconnecting* state from **0.3.7**; accounts, sign-up and the profile from **0.3.8**).

Start it with one command (it starts the scanner, `pentest-agent`, itself):

```bash
uv run --project chatbots/mcp_chatbot python chatbots/ui/serve_ui.py
```

The chatbot talks to the scanner **over MCP only**: there is no A2A in the chatbot.

## The page opens at once; the MCP light shows when scans work

The page and the chat open right away, without waiting for the scanner. Starting the scanner can
take a few minutes (it brings up the Kubernetes sandbox first).

```mermaid
flowchart LR
    A["Page opens"] --> B["MCP light red<br/>(scanner starting)"]
    B --> C{"Scanner answers /healthz<br/>and serves MCP?"}
    C -- no --> B
    C -- yes --> D{"Every required tool<br/>active?"}
    D -- no --> E["MCP red<br/>(names the missing tool)"]
    D -- yes --> F["MCP green<br/>tools in use"]
```

| Light | Meaning |
| --- | --- |
| **Red: starting** | The scanner has not answered yet (first start). |
| **Red: reconnecting, please wait** | MCP was green and the scanner stopped answering: it is restarting with a new allowlist, or the connection dropped. The chatbot keeps trying every few seconds. |
| **Red: not available / switched off** | The scanner does not serve MCP, MCP is switched off, or a required tool is not active. |
| **Green** | The scanner's MCP answered and every required tool is active. The chat uses the tools now. |

The chatbot checks the scanner every `CHATBOT_MCP_CHECK_SECONDS` (3 s). Click the light for the
**MCP panel**: the state, why, and one row per tool.

## What the chat answers while MCP is red

You can type at any time. While MCP is red:

| You ask | Answer |
| --- | --- |
| An ordinary question ("hello", "what is the capital of France?", how the page works) | A normal answer from an assistant with **no tools**. |
| Anything about a scan: a website link, URL, host name or IP address, code in any form (pasted code, snippets, file names, archives), a git or repository link, or scan words (scan, pentest, vulnerability, findings, report, OWASP, XSS ...) | The fixed answer *"... I cannot process this request now. Ask again once the MCP status at the top of the page turns green."* While **reconnecting** it starts with *"Please wait while we reconnect to the scanner."* The model is **not called**. |

Two layers keep scan requests out while MCP is down:

1. **A fixed check before the model** (`guardrails.scan_topic`). It does not depend on the model
   obeying anything.
2. **The offline prompt** (`chatbots/mcp_chatbot/offline_prompt.md`) tells the tool-less assistant
   the same rules, and never to claim that a scan ran.

Without an LLM configured, every message gets the fixed answer. Uploads, sign-in answers, reports
and the policy bar answer 503 while MCP is red, and a scan waiting for approval stays pending:
approve it again once the light is green.

## Switching MCP and single tools off

In the MCP panel you can turn **MCP as a whole** off or on, and switch **each tool** off or on.
Use it when a tool misbehaves: switch it off, and the chat is told that tool is not active.

| Setting | Default | What it does |
| --- | --- | --- |
| `CHATBOT_MCP_ENABLED` / `--no-mcp` | `true` | Starts the chatbot with MCP on or off. |
| `CHATBOT_REQUIRED_TOOLS` / `--require-tool` | `scan_policy,start_scan,watch_scan` | Tools the chatbot cannot work without. If one is off or not offered by the scanner, **MCP as a whole is red**. `none` = no required tool. |
| `CHATBOT_DISABLED_TOOLS` / `--disable-tool` | empty | Chat tools switched off from the start. |
| `MCP_DISABLED_TOOLS` (scanner's `.env`) | empty | Tools the scanner does not offer at all. |
| `CHATBOT_MCP_CHECK_SECONDS` | `3` | How often the chatbot checks the scanner. |

The model's prompt always lists the tools that are active now and those that are not (with the
reason). A request that needs an inactive tool gets "I cannot process this request now because
that tool is not active".

## Allowed targets while the scanner is starting

The **Allowed targets** bar lists the hosts the scanner may scan (the scanner's
`MCP_ALLOWED_TARGETS`, set from the page). You can add or remove a host even while the scanner is
still starting:

- the list is saved at once, and the page and the message box stay usable;
- as soon as the scanner is up it restarts **once** with the new list (the light shows
  *reconnecting: please wait* for that restart, then green).

Once the scanner is up, a change restarts it right away; during that restart the page is locked,
every tab shows why, and the chat note says *"please wait while we reconnect to the scanner"*:
it is a planned restart, not a failure.

## Troubleshooting

| You see | Do this |
| --- | --- |
| The light says "reconnecting: please wait" | The scanner is restarting (for example after you changed Allowed targets) or the connection dropped. Wait: it turns green on its own. |
| The light stays red with "not answering" | The scanner is still starting (Kubernetes bring-up takes up to `K8S_STARTUP_WAIT_SECONDS`). Its log: `data/logs/chatbot-scanner.log`. See [Kubernetes sandbox: start and stop](Kubernetes-Sandbox-Lifecycle). |
| The light is red and names a tool | A required tool is switched off or the scanner does not offer it: switch it on in the MCP panel, or check `MCP_DISABLED_TOOLS`. |
| Every message gets "cannot process" | MCP is red and the message is about a scan, or no LLM is configured. |
| The light was red in a background tab | Polling pauses while the tab is hidden; it updates as soon as you switch back. |

## Sign in or create an account (from 0.3.8)

With user accounts, the chat page opens on a sign-in card with two tabs:

- **Sign in:** your user name or e-mail and password, then the MFA code if MFA is on. Only approved
  accounts with the `mcp_user` or `admin` role get in. The operator's launch link still works.
- **Create account** (shown only when the scanner takes new accounts): user name, optional e-mail
  (you get a mail when you are approved), and the password twice. The page shows the scanner's
  minimum password length.

A new account is always **pending**: nobody is signed in until an admin approves it. The admins'
notice says it was asked for on the MCP chat page. Ask for the `mcp_user` role, because the chat
needs it. The page server passes the password to the scanner and never stores or logs it. Every
request comes from the page server's one address, so one chat page can ask for at most 5 accounts
an hour.

## Your profile on the chat page (from 0.3.8)

With user accounts, the **person symbol** next to your name opens your profile. It shows today's
allowances (chat messages, MCP scans, scans on your own key), your **My LLM key** settings
(provider, model, key; Test, Save and use, Delete) and your **LLM source**: *My key* or *System
LLM*. These are the same settings as the console's profile, stored with your account.

With *My key*, scans you approve in the chat run on your own key, with no daily scan limit. A
single-use pass carries this from the page to the scanner; it never contains the key. Chat messages
keep their own allowance. Details: [User accounts and your own LLM key](User-Accounts-and-Own-LLM-Key).

