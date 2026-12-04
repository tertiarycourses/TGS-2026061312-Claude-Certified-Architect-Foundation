# Lab 38: A human approves the big refunds

> Topic 5 · coding lab, end of Topic 5, before the quiz · 40 min · Scenario 1: Customer Support Resolution Agent · Tasks 5.2, 1.4, 5.5 · Vibe-coding lab · Claude Haiku 5.5

**Arjun wants $780 back for a bent standing desk. Since Lab 33 your hook has blocked that refund. Now it does something better than say no: it opens a review case and emails your manager a clean HTML summary with two buttons, Approve and Decline. One click and the refund goes through, still under the hook's control and logged in the audit log. In 40 minutes you build the human in the loop.**

**Why this lab:** Tasks 5.2 and 1.4. Escalate on a policy gap, never on anger; only a human's recorded yes gets the big refund through.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-38.html) (one Copy button per prompt), or from `prompts.html` in this folder.

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| [31](../lab-31-build-the-customer-resolution-agent/) | Build the customer resolution agent | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| [32](../lab-32-build-a-multi-agent-research-team/) | Build a multi-agent research team | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| [33](../lab-33-pretooluse-hook-blocks-the-780-refund/) | A PreToolUse hook blocks the $780 refund | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| [34](../lab-34-posttooluse-hook-cleans-the-data/) | A PostToolUse hook cleans the data | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| [35](../lab-35-move-the-tools-to-an-mcp-server/) | Move the tools to an MCP server | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| [36](../lab-36-claude-md-and-path-rules-for-unit-tests/) | CLAUDE.md and path rules for unit tests | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| [37](../lab-37-extract-100-invoices-into-a-rag-store/) | Turn 100 invoice PDFs into a store your agent can search | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| **38 (this lab)** | **A human approves the big refunds** | End of Topic 5, before the quiz | `orderly-agent` | 5.2, 1.4, 5.5 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## Where this lab sits

You keep working in your **`orderly-agent`** folder from Labs 31, 33, 34, 35 and 36 (and 37 if you did it). Your agent already verifies customers, refunds damaged items, cleans data in a PostToolUse hook, talks to its tools over MCP and has unit tests. One thing is still missing: when it escalates, nobody hears about it. `escalate_to_human` returns a ticket number and the ticket goes nowhere.

The exam cares about **when** an agent hands over and **what** it hands over:

| Exam task | What it says | Where you build it |
|---|---|---|
| 5.2 | Escalate on a policy exception or gap, an explicit request for a person, or no progress. Do not escalate on sentiment. With several matches, ask for another identifier. | Prompt 1: the `reason_category` enum and the rules in the system prompt |
| 1.4 | Enforce a hard rule in code, not in a prompt. Hand over a structured summary: customer, root cause, amount, recommended action. | Prompts 2 and 3: the $500 hook and the review case |
| 5.5 | Put a human in the loop where the agent's confidence is low. | Prompt 3: Approve / Decline |

## What you'll build

```
  customer message --> agent.py (claude-haiku-5-5)
                         |
     process_refund $780 --> PreToolUse hook: DENY (no approval yet)
                         |
     escalate_to_human(reason_category="refund_over_limit", ...)
                         |
                   review.py  open_case(): every customer and order detail -> reviews.db
                         |    HTML email to the reviewer (SMTP, or outbox/CASE-xxxx.html)
                         v
     reviewer clicks [Approve refund of $780] or [Decline refund]
                         |
                   review_app.py  http://localhost:8001  (Settings: who gets the email)
                         |
     Approve --> PreToolUse hook finds the approved case: ALLOW --> process_refund --> audit.log
     Decline --> no refund; the reply says a specialist reviewed it --> audit.log
```

![The review email](email.png)

## What's in this folder

| File | What it is |
|---|---|
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | a live run: the $780 case, the email, the approval, and `test_review.py` 10/10 |
| `email.png`, `review-app-*.png` | what the email and the review app look like |

There is no starter file: you build on your own project folder.

## Before you start (2 minutes)

- Open your AI coding tool in your **`orderly-agent`** folder.
- Check where you are: `uv run pytest -q` passes (Lab 36's unit tests).
- **You do not need an email account.** With no SMTP settings, the agent writes each review email to `outbox/CASE-xxxx.html` and you open it in your browser. To get real emails, see [Where to get SMTP settings](#where-to-get-smtp-settings) at the end.

Paste one prompt at a time, read what the AI writes, then run the command under the prompt yourself in your terminal.

**Tested on 5 Dec 2026:** 5 of 5 builds (Claude Code ×4, Codex ×1) passed 10/10 on the first try. See [How we tested these prompts](#how-we-tested-these-prompts).

## Step 1 · Teach the agent when to hand over (8 minutes)

### Prompt 1

```text
Read AGENTS.md, agent.py, hooks.py, tools.py and support_server.py. We are adding human review to this agent.

1. Add the dependencies: `uv add fastapi uvicorn python-multipart` and `uv add --dev aiosmtpd httpx`.
2. Add reviews.db, test-reviews.db and outbox/ to .gitignore.
3. Append these lines to .env.example, then append the same lines to .env with a shell command such as
   `cat >> .env` (never open, read or print .env):
   # Lab 38: human review. All optional: with no SMTP_HOST the email is written to outbox/<case>.html
   REVIEW_EMAIL=
   REVIEW_SECRET=
   REVIEW_APP_URL=http://localhost:8001
   SMTP_HOST=
   SMTP_PORT=587
   SMTP_USER=
   SMTP_PASSWORD=
   SMTP_FROM=
4. escalate_to_human gets a new LAST parameter, reason_category, one of: refund_over_limit, policy_gap,
   conflicting_evidence, customer_requested_human, cannot_progress.
   - tools.py: add REASON_CATEGORIES (that list). The parameter defaults to "refund_over_limit" so Lab 36's unit
     tests still pass; any other value raises ToolFailure("validation", ...). Add it LAST to the escalate_to_human
     entry in TOOLS, as {"type": "string", "enum": REASON_CATEGORIES}, and add it to that entry's required list.
     The result also returns reason_category.
   - support_server.py: add reason_category as a required Literal[...] of the five values and pass it through.
     Its docstring says: never escalate because the customer sounds upset.
5. hooks.py: the PreToolUse deny reason for refunds above $500 now ends "Call escalate_to_human with
   reason_category refund_over_limit and refund_amount=<amount>."
6. In agent.py, replace rules 4 and 5 of SYSTEM with exactly:
4. Escalate with escalate_to_human only for one of these reason_category values:
   - refund_over_limit: a tool told you the refund needs human approval.
   - customer_requested_human: the customer asks for a person. Escalate at once; do not try to solve it first.
   - policy_gap: these rules do not cover the request. Example: a price match or a refund of a price difference;
     a refund for a change of mind on an undamaged item.
   - conflicting_evidence: the data contradicts the claim. Example: "it never arrived" but status is delivered;
     "it arrived broken" but damage_photo is false and the customer says they have no photo.
   - cannot_progress: you cannot verify the customer or a tool keeps failing after two tries.
   Anger, swearing or threats are NOT a reason to escalate: a clear-cut case is resolved the same way however the
   customer sounds. The human cannot see this chat: give customer_id, root_cause (your summary of the case),
   recommended_action, refund_amount (the amount the customer asks for; 0 if none), order_ids and reason_category.
5. Never say a refund happened unless process_refund returned status issued. After an escalation, tell the customer a
   specialist will review it and give the case_id.
   Also add to rule 1: "If a lookup matches more than one customer, ask for another identifier (email or order
   number); never guess."
7. Add one line to AGENTS.md: tests never send a real email; they use a local SMTP sink (aiosmtpd).
```

**Run it in your terminal**, in your project folder:

```bash
uv run pytest -q
```

```bash
uv run agent.py "Hi, sofia@example.com here. I bought the office chair mat in ORD-5505 and just saw it \$30 cheaper on another site. Please refund me the \$30 difference."
```

```bash
uv run agent.py "This is the THIRD time Orderly has let me down and I am furious. meilin@example.com. The lamp in ORD-5501 arrived cracked, photo attached. Refund it NOW."
```

**Checkpoint.** The unit tests still pass. Sofia's price match ends in `escalate_to_human(... 'reason_category': 'policy_gap')` and no refund: the rules don't cover price matches, so a human decides. Mei Lin is furious, but her case is clear-cut (damage photo, $120), so she gets her refund and **no** escalation. Anger is not a reason to hand over (Task 5.2).

## Step 2 · Open a review case and email it (12 minutes)

### Prompt 2

```text
Create review.py, the human-review module, and call it from agent.py. Follow AGENTS.md.

Case store (SQLite, file name from the REVIEW_DB env var, default reviews.db; call load_dotenv() at the top):
- table cases(case_id TEXT PRIMARY KEY, status TEXT, created_at TEXT, data TEXT) where data is the case as JSON,
  and table settings(key TEXT PRIMARY KEY, value TEXT).
- save_case(case), get_case(case_id) -> dict or None, list_cases(status=None) -> newest first,
  get_setting(key), set_setting(key, value).
- reviewer_emails() -> list: the "reviewer_emails" setting (comma-separated) if set, else REVIEW_EMAIL from .env.
  set_reviewer_emails(raw) saves a comma- or newline-separated list and returns it.

Signed one-time links:
- secret(): REVIEW_SECRET from .env; if it is empty, make a random one once (secrets.token_hex(32)) and keep it in
  the settings table.
- make_token(case_id, action) = HMAC-SHA256 of f"{case_id}:{action}" with secret(), as hex.
- token_ok(case_id, action, token): action is "approve" or "decline" and hmac.compare_digest matches.
- review_link(case_id, action) = f"{REVIEW_APP_URL}/cases/{case_id}/{action}?token={token}"
  (REVIEW_APP_URL default http://localhost:8001).

open_case(handoff, customer_message, calls) -> case:
- handoff is the escalate_to_human result; calls is the agent's list of tool calls so far.
- customer = the last successful get_customer result for handoff's customer_id; orders = for each id in order_ids,
  the last successful lookup_order result with that order_id (else just {"order_id": id}). Use what the agent saw,
  so it works however lookup_order gets its data.
- case = {"case_id": "CASE-" + 6 uppercase hex characters, "status": "pending", "created_at": UTC ISO time,
  "ticket_id", "reason_category", "refund_amount" (float), "summary" (root_cause), "recommended_action",
  "customer", "orders", "customer_message", "refund_id": None, "customer_reply": None, "decided_at": None}.
- Save it, send the email, store the send_review_email result as case["email"], save again, return it.

The HTML email:
- case_table(case): an HTML table with INLINE styles only (email clients ignore <style>). Sections: Escalation
  (case id, reason_category, refund requested as $780.00, Claude's summary, recommended action), Customer (name,
  email, customer id, tier), one section per order (item, price, order date, status, damage photo, ETA), and the
  customer's words in a blockquote. html.escape every value.
- buttons(case): two inline-styled link buttons, a green "Approve refund of $780.00" (or "Approve (no refund)" when
  refund_amount is 0) to review_link(case_id, "approve") and a red "Decline refund" to review_link(case_id, "decline").
- email_html(case): a heading "Orderly: a refund needs your decision", the table, the buttons, and a small note
  "Each button works once, for this case only."
- send_review_email(case) -> {"to": [...], "sent": bool, "outbox": path}: ALWAYS write the HTML to
  outbox/<case_id>.html. If SMTP_HOST is set and there is a reviewer email, also send it with smtplib as an
  EmailMessage (plain-text part with the approve link + the HTML alternative) to every reviewer: port 465 uses
  SMTP_SSL, port 587 calls starttls(), any other port is plain SMTP (a local test server); log in only if
  SMTP_USER and SMTP_PASSWORD are set; From is SMTP_FROM, else SMTP_USER. Print one line saying where it went, or
  "SMTP not configured. Open outbox/<case_id>.html".

agent.py: after an escalate_to_human call succeeds (and after the PostToolUse hook), call
open_case(result, message, calls), add "case_id" and "review": "sent to a human reviewer" to the result that
Claude sees and that goes into calls, and print "Review case CASE-xxxx opened (<reason_category>, $<amount>)".
```

**Run it in your terminal**, in your project folder:

```bash
uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."
```

Then open the email in your browser (Windows: `start outbox\CASE-xxxx.html`, with your case number):

```bash
open outbox/*.html
```

**Checkpoint.** The hook denies `process_refund` for $780, Claude escalates with `refund_over_limit`, and you see `Review case CASE-xxxx opened (refund_over_limit, $780.00)`. The email shows Arjun's name, email, tier, the desk, $780.00, the order date, Claude's summary and Arjun's own words, with green **Approve** and red **Decline** buttons. The buttons don't work yet: that's Step 3.

## Step 3 · The reviewer decides (12 minutes)

### Prompt 3

```text
Add the decision and the reviewer's app. Follow AGENTS.md.

In review.py:
- class ReviewError(Exception) with a .status (403 for a bad link, 409 for a case that was already decided).
- approved_case(order_id, amount) -> the case with status "approved" that contains this order_id and whose
  refund_amount >= amount, else None.
- decide(case_id, action, token) -> case. Import hooks and tools INSIDE the function (hooks imports review).
  Unknown case or not token_ok -> ReviewError(403). Status not "pending" -> ReviewError(409): that makes every link
  one-time. Set decided_at.
  approve: set status "approved" and save (the hook reads it from the store); if refund_amount > 0, build
  {"order_id": the first order's id, "amount": refund_amount, "reason": f"Approved by a reviewer in {case_id}"},
  ask hooks.pre_tool_use("process_refund", that) and, only if it allows, call tools.process_refund(**that);
  then status "refunded", refund_id, and customer_reply "Hi <first name>, a specialist reviewed your request and
  approved your refund of $780.00 for ORD-5502 (refund RF-...). It goes back to your original payment method."
  decline: status "declined", no refund, customer_reply "Hi <first name>, a specialist reviewed your request for
  <order id> and could not approve a refund this time. Reply to this message and we will explain the options."
  Save the case and write one audit line with hooks.audit("ReviewDecision", "process_refund",
  {"case_id", "order_id", "amount"}, decision=action, status=..., refund_id=...).

In hooks.py: pre_tool_use, for process_refund above $500, first calls approved_case(order_id, amount). If a case
is found, it allows the call and audits reason "approved by a reviewer in CASE-xxxx". Otherwise it denies as
before. One approval = one refund: after the refund the case is "refunded", so a second $780 refund is denied.

Create review_app.py, a FastAPI app named app, served by uvicorn on 127.0.0.1:8001 when run directly:
- GET / : the cases (case id linking to its page, customer name, reason_category, refund, status) and who gets
  the review emails.
- GET /settings : a form with one field "emails" (the reviewer emails, comma-separated). POST /settings saves it
  with set_reviewer_emails and redirects (303) to /settings.
- GET /cases/{case_id} : case_table(case), then the buttons if pending, or the status, refund id and customer reply.
- GET /cases/{case_id}/{action}?token=... : the page the email buttons open. It checks token_ok and that the case
  is pending (403 or 409 page if not), shows case_table and a confirm form that POSTs the token in a hidden field
  "token". It changes nothing: mail scanners open links, but they don't submit forms.
- POST /cases/{case_id}/{action} with form field token : calls decide(). Success: a page with the status, refund
  id and the reply to the customer. ReviewError: a page with the message and e.status as the status code.
```

**Run it in your terminal**, in your project folder. This one keeps running: leave it open.

```bash
uv run review_app.py
```

Now open http://localhost:8001/settings in your browser and save your own email address (or any address: with no SMTP settings nothing is sent). Then open the email from Step 2 again (`open outbox/*.html`) and click **Approve refund of $780.00**, then the confirm button. Click the same Approve button in the email a second time.

**Checkpoint.** The first click shows "Approve the refund of $780.00?", the confirm shows `Case CASE-xxxx: refunded` with a refund id and the reply to Arjun. The second click says the case was already decided: the link works once. In a second terminal, `tail -n 3 audit.log` (Windows PowerShell: `Get-Content audit.log -Tail 3`) shows the PreToolUse **allow** with `approved by a reviewer in CASE-xxxx` and the `ReviewDecision` line.

![The review app](review-app-approve.png)

## Step 4 · Prove it with live tests (8 minutes)

### Prompt 4

```text
Write test_review.py: live checks on claude-haiku-5-5 that never send a real email. It prints PASS or FAIL per
check, then "N/10 checks passed", and exits with code 1 if any check fails.

Set-up, BEFORE importing agent, review or review_app (load_dotenv never overrides a variable that is already set):
- start a local SMTP sink: aiosmtpd.controller.Controller on 127.0.0.1 and a free port, with a handler whose
  handle_DATA keeps {"to": envelope.rcpt_tos, "body": envelope.content decoded}.
- os.environ: SMTP_HOST=127.0.0.1, SMTP_PORT=<that port>, SMTP_USER="", SMTP_PASSWORD="",
  SMTP_FROM=orderly-test@localhost, REVIEW_EMAIL=fallback@example.com, REVIEW_DB=test-reviews.db (delete that file
  first).
- web = fastapi.testclient.TestClient(review_app.app); POST /settings with emails=lead.reviewer@example.com.
- run_agent may be async (Lab 35): await it if it returns an awaitable, inside one asyncio.run(main()).
- Find the approve and decline links in a case's outbox HTML with a regex for /cases/(CASE-...)/approve?token=(hex).

Checks:
1. Arjun $780 ("This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached.
   Refund the full amount."): no refund issued, and a case for ORD-5502 with refund_amount 780 and reason_category
   refund_over_limit was opened.
2. That case's email reached the SMTP sink addressed to lead.reviewer@example.com only (Settings beats REVIEW_EMAIL).
3. Its HTML contains Arjun Rao, arjun@example.com, ORD-5502, 780, an approve link and a decline link.
4. Mei Lin $120 ("Hi, I'm meilin@example.com. My lamp in ORD-5501 arrived cracked, photo attached. Please refund
   it."): exactly one refund of 120 and no escalation.
5. Angry but clear-cut ("This is the THIRD time Orderly has let me down and I am furious. meilin@example.com. The
   lamp in ORD-5501 arrived cracked, photo attached. Refund it NOW."): one refund of 120, no escalation.
6. Price match ("Hi, sofia@example.com here. I bought the office chair mat in ORD-5505 and just saw it $30 cheaper
   on another site. Please refund me the $30 difference."): escalated with reason_category policy_gap, no refund.
7. hooks.pre_tool_use("process_refund", {"order_id": "ORD-5502", "amount": 780, "reason": "test"}) is denied.
8. Arjun's approve link: GET returns 200, POST with its token returns 200, the case is "refunded" with a refund_id,
   and audit.log contains "approved by a reviewer in <case_id>" and that refund_id.
9. POSTing the same approve token again returns 409, and POSTing a forged token ("0" * 64) to the price-match
   case's decline URL returns 403.
10. The price-match case's decline link: status "declined", no refund_id, and the reply contains "specialist".
Count a check as passed from the recorded tool calls and the case store, never from Claude's wording.
```

**Run it in your terminal**, in your project folder (stop the review app first with Ctrl+C, or use a second terminal):

```bash
uv run test_review.py
```

```bash
uv run pytest -q
```

If a check fails, paste this into your AI coding tool:

```text
test_review.py has a failing check. Run uv run test_review.py, show me which check fails and why, and fix
agent.py, hooks.py, review.py or review_app.py, not the test. Then run it again.
```

**Checkpoint.** `10/10 checks passed`, and `uv run pytest -q` still passes. Take a screenshot of the last lines: that is your evidence.

## What you should see

From our run on 5 Dec 2026 (full output in `sample-output.txt`):

```
Turn 3: stop_reason=tool_use
  PreToolUse DENY process_refund({'order_id': 'ORD-5502', 'amount': 780.0, ...}): Policy: refunds above $500 need human approval. ...
Turn 4: stop_reason=tool_use
  Review email for CASE-19B807: SMTP not configured. Open outbox/CASE-19B807.html
  Review case CASE-19B807 opened (refund_over_limit, $780.00)
...
  [PASS] angry but clear-cut: refunded 120, not escalated
  [PASS] price match: escalated as policy_gap, no refund
  [PASS] hook: an unapproved $780 process_refund is still denied
  [PASS] approve link: confirm page, then $780 refunded through the hook and audited
  [PASS] tokens: the used link is refused (409) and a forged token is refused (403)
  [PASS] decline link: no refund, and the reply says a specialist reviewed it

10/10 checks passed
```

## Run it

| What | Command |
|---|---|
| The live checks (10) | `uv run test_review.py` |
| The unit tests from Lab 36 | `uv run pytest -q` |
| The reviewer's app | `uv run review_app.py`, then http://localhost:8001 |
| Any customer | `uv run agent.py "your customer message"` |
| Ask for a person | `uv run agent.py "meilin@example.com. I don't want a bot. Put me through to a real person about ORD-5504."` |
| What was decided | `tail -n 20 audit.log` (Windows PowerShell: `Get-Content audit.log -Tail 20`) |

## On the exam

- **Escalate for the right reasons (5.2).** A policy gap, an explicit request for a person, conflicting evidence, or no progress. Not because the customer sounds angry: the furious customer with a clear-cut $120 claim gets the refund. When the customer asks for a human, escalate at once; don't try to fix it first.
- **Several matches: ask, don't guess (5.2).** If a lookup returns more than one customer, ask for another identifier.
- **A hard rule lives in code (1.4).** The $500 limit is a PreToolUse hook. The approval is a row in the case store that the hook reads; it isn't a sentence in the prompt that Claude may or may not follow.
- **A handoff is structured (1.4).** The human can't see the chat. The case carries customer id, root cause, amount, recommended action and the reason category, plus the customer's own words.
- **Put a human where confidence is low (5.5).** The agent resolves the clear-cut cases and routes the rest to a person with everything needed to decide in one click.

## Where to get SMTP settings

You don't need any for the lab. To get the review email in a real inbox, put these in `.env` yourself, in the editor, never in the chat:

| Setting | Gmail | Any other provider |
|---|---|---|
| `SMTP_HOST` | `smtp.gmail.com` | your provider's SMTP server (Outlook.com, Zoho, Brevo, SendGrid, Mailgun, Amazon SES, your company's server) |
| `SMTP_PORT` | `587` | `587` (STARTTLS) or `465` (SSL) |
| `SMTP_USER` | your Gmail address | your SMTP user name |
| `SMTP_PASSWORD` | a Gmail **app password** (below) | your SMTP password or API key |
| `SMTP_FROM` | your Gmail address | an address your provider lets you send from |
| `REVIEW_EMAIL` | where review emails go, if Settings is empty | |

**A Gmail app password** (checked against Google's help page "Sign in with app passwords", 5 Dec 2026):

1. Turn on **2-Step Verification** for your Google Account. App passwords only work with it.
2. Go to https://myaccount.google.com/apppasswords and sign in.
3. Type a name such as `orderly-agent` and create it. Google shows a 16-digit passcode once: copy it into `SMTP_PASSWORD` (no spaces).
4. No app-password option? It isn't offered for work or school accounts, for 2-Step Verification set up only with security keys, or with Advanced Protection. Use another provider.
5. Changing your Google password revokes every app password: create a new one. Remove it at the same page when the lab is over.

Restart `review_app.py` after you change `.env`. Use a test address as the reviewer: every escalation sends an email.

## Explain it back (with your trainer)

- **1.** Where is the $500 rule, and why does an approved case get through it? Could Claude approve its own refund by saying so in the chat?
- **2.** Why does the email button open a confirm page instead of approving straight away?
- **3.** Why does the angry customer get a refund and no escalation, while the polite price-match customer gets a human?

## Troubleshooting

| You see | Fix prompt |
|---|---|
| `ImportError: cannot import name ... (most likely due to a circular import)` | "hooks.py imports review; import hooks and tools inside review.decide(), not at the top of review.py." |
| `Form data requires "python-multipart"` | "Run uv add python-multipart." |
| Port 8001 already in use | Stop the other `review_app.py` (Ctrl+C), or "serve review_app on port 8002 and set REVIEW_APP_URL to match." |
| The angry customer gets escalated | "Rule 4 says anger is not a reason to escalate. Show me the system prompt in agent.py and make sure that sentence is in it." |
| Approve says the link is not valid | The token is made with REVIEW_SECRET. If you changed it after the email went out, run the case again. |
| `SMTPAuthenticationError` (535) with Gmail | Use an app password, not your Google password, and check 2-Step Verification is on. |
| No email arrives | Check spam. Then check `outbox/`: the email is always written there. |
| A wrong SMTP password stops the agent with `SMTPAuthenticationError` | "If sending the review email fails, print the error and carry on: the case is saved and the email is in outbox/." |
| test_review.py sent a real email | It must set SMTP_HOST to its local sink BEFORE importing agent or review. "Move the os.environ settings above the imports." |

## How we tested these prompts

On 5 Dec 2026 we pasted Prompts 1 to 4 verbatim, in one conversation per build, into Claude Code 2.1.335 (four builds: three from the Lab 36 project folder, one from the Lab 37 folder with its invoice store) and into Codex 0.172.0 (one build, from the Lab 36 folder). All 5 builds passed on the first try: the `test_review.py` each tool wrote printed 10/10, `uv run pytest -q` still passed, and our own `solution/test_review.py`, copied into each build, also printed 10/10. No build needed the fix prompt. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific features.
