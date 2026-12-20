# Lab 38: A human approves the big refunds

> Topic 5 · coding lab, end of Topic 5, before the quiz · 30 min · Scenario 1: Customer Support Resolution Agent · Tasks 1.4, 5.2 · Vibe-coding lab · Claude Haiku 5.5

**Arjun wants $780 back for a bent standing desk. Since Lab 33 your hook has said no, and the refund went nowhere. Now the "no" lands in your inbox: an email with Arjun's case and two buttons, Approve and Decline. You click Approve, and the $780 goes through the same hook, because this time a human said yes. Two prompts, 30 minutes.**

**Why this lab:** Tasks 1.4 and 5.2. The $500 rule lives in code, the handoff carries every fact a person needs, and only a human's recorded yes gets the big refund through.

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
| **38 (this lab)** | **A human approves the big refunds** | End of Topic 5, before the quiz | `orderly-agent` | 1.4, 5.2 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## Where this lab sits

You keep working in your **`orderly-agent`** folder from Labs 31, 33, 34, 35 and 36 (and 37 if you did it). Your agent verifies customers, refunds damaged items and talks to its tools over MCP. Its PreToolUse hook stops any refund above $500 and tells Claude to call `escalate_to_human`. But that ticket goes nowhere: nobody hears about it, and nobody can say yes.

This lab closes the loop:

```
  "Refund my $780 desk" --> agent.py (claude-haiku-5-5)
                              |
       process_refund $780 --> PreToolUse hook: DENY (no human has approved it)
                              |
       escalate_to_human ---> review.py: case CASE-xxxxxx saved in reviews.json
                              |            email to you through Resend
                              v
       you click [Approve $780.00] in your inbox
                              |
       review_app.py (localhost:8001): "Approve the refund of $780.00 for Arjun Rao?"  [Confirm]
                              |
       PreToolUse hook finds the approved case: ALLOW --> process_refund --> RF-xxxxxx, audit.log
```

![The review email](email.png)

## What's in this folder

| File | What it is |
|---|---|
| `prompts.html` | both prompts below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | a reference run: Arjun's $780 waits for a human, the email, the approval, the audit log (Claude's turns replayed from our recorded 5 Dec 2026 live run; a stand-in took the Resend call, nothing was emailed) |
| `email.png`, `review-app-approve.png`, `review-app-done.png` | the review email, the confirm page and the result |

There is no starter file: you build on your own project folder.

## Before you start (5 minutes)

- Open your AI coding tool in your **`orderly-agent`** folder.
- **Get a free Resend API key.** [Resend](https://resend.com) sends email from code: one API call, no mail server.
- Sign up at [resend.com/signup](https://resend.com/signup) **with the email address where you want the review emails**. That address is your reviewer. Signed up before, or with Google or GitHub? Open [resend.com/settings/team](https://resend.com/settings/team): the email under **Members** is the only one that works in this lab.
- Next, open [resend.com/api-keys](https://resend.com/api-keys), click **Create API Key**, name it `orderly-agent` and choose **Sending access**.
- Copy the key. It starts with `re_`, and Resend shows it only once. You paste it into `.env` after Prompt 1, in the editor, **never into the AI chat**.

**Why your own address?** Until you verify a domain of your own, Resend sends from its test address `onboarding@resend.dev`, and that address can only send to the email you signed up with. Any other address, even another inbox of your own, gets a 403 and no email. In this lab you are the reviewer, so that's all you need. The free plan allows 3,000 emails a month. (Checked on resend.com on 6 Dec 2026.)

**No Resend key?** The lab still works: the email is always saved to `outbox/CASE-xxxxxx.html` as well, and you open it in your browser.

**You run the code yourself.** A prompt writes the code; the command under **Run it in your terminal** runs it.

**Tested on 6 Dec 2026:** 8 of 8 builds (Claude Code ×4, Codex ×4) passed all 13 of our checks on the first try. See [How we tested these prompts](#how-we-tested-these-prompts).

## Step 1 · Email the reviewer (10 minutes)

### Prompt 1

```text
Read AGENTS.md, agent.py, hooks.py and tools.py. A refund above $500 already stops at the PreToolUse hook, and
Claude then calls escalate_to_human. Now a person must hear about it: we email them the case with two buttons,
Approve and Decline. Don't run agent.py yourself: I run it after this prompt.

1. Run `uv add resend fastapi uvicorn python-multipart`. Add reviews.json and outbox/ to .gitignore.
2. Append these lines to .env.example, then append the same lines to .env with a shell command such as
   `cat >> .env` (never open, read or print .env):
   # Lab 38: human review by email (Resend)
   RESEND_API_KEY=
   REVIEW_EMAIL=
   RESEND_FROM=Orderly <onboarding@resend.dev>
   REVIEW_APP_URL=http://localhost:8001
3. Create review.py (call load_dotenv() at the top). Keep it short and plain, about 100 lines, and portable: no file
   locking (fcntl does not exist on Windows; one person reviews at a time).
   - Cases live in reviews.json, a dict of case_id -> case: load_cases(), get_case(case_id), save_case(case).
   - open_case(handoff, customer, order) -> case. handoff is the escalate_to_human result; customer and order are
     the get_customer and lookup_order results Claude saw. The case is {"case_id": "CASE-" + 6 uppercase hex
     characters, "status": "pending", "token": secrets.token_hex(16), "order_id", "item", "amount" (float, the
     handoff's refund_amount), "customer" (name, email, tier), "summary" (root_cause), "recommended_action",
     "refund_id": None}. Save it, email it, return it.
   - link(case, action) = f"{REVIEW_APP_URL}/cases/{case_id}/{action}?token={token}", action approve or decline.
   - The email is HTML with inline styles only (email clients ignore <style>): a heading "Refund of $780.00 needs
     your approval", a table (customer name, email and tier; order id and item; amount; Claude's summary;
     recommended action; html.escape every value), then a green "Approve $780.00" button and a red "Decline" button
     linking to the two links. Always write it to outbox/<case_id>.html. If RESEND_API_KEY and REVIEW_EMAIL are
     set, also send it with the resend package: resend.api_key = RESEND_API_KEY, then resend.Emails.send({"from":
     RESEND_FROM, "to": [REVIEW_EMAIL], "subject": "Approve a $780.00 refund for ORD-5502? (CASE-xxxxxx)",
     "html": ...}) and print "Review email sent to <REVIEW_EMAIL>". Otherwise print "No RESEND_API_KEY: open
     outbox/<case_id>.html". If sending fails, print the error and carry on: the case is saved.
4. agent.py: after escalate_to_human succeeds with a refund_amount above hooks.REFUND_LIMIT, call open_case with
   that result and the latest successful get_customer and lookup_order results in calls, add "case_id" to the
   result Claude sees, and print "Review case CASE-xxxxxx opened ($780.00)". Add to rule 5 of SYSTEM: "After
   escalate_to_human, tell the customer a person will review the refund and give them the case_id."
```

**Now paste your key.** Open `.env` in the editor and fill in two lines: `RESEND_API_KEY=re_...` (your key) and `REVIEW_EMAIL=` the address you signed up to Resend with, exactly as [resend.com/settings/team](https://resend.com/settings/team) shows it under **Members**. Save the file.

**Run it in your terminal**, in your project folder:

```bash
uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."
```

**Checkpoint.** The hook denies `process_refund` for $780, Claude calls `escalate_to_human`, and you see `Review case CASE-xxxxxx opened ($780.00)` and `Review email sent to <you>`. Arjun is told a person will review it, with the case number. **Open your inbox:** the email shows Arjun Rao, his tier, the standing desk, $780.00, Claude's summary and two buttons. (Not there? Check spam, or open the copy: `open outbox/*.html`, on Windows `start outbox\CASE-xxxxxx.html`.) The buttons don't work yet: that's Step 2.

## Step 2 · Your click decides (10 minutes)

### Prompt 2

```text
Now the reviewer's click decides. Follow AGENTS.md. Don't start review_app.py yourself: I run it after this prompt.

1. review.py:
   - approved_case(order_id, amount) -> the case with status "approved" for this order_id whose amount >= amount,
     else None.
   - class ReviewError(Exception) with a .status: 403 for a bad link, 409 for a case already decided.
   - decide(case_id, action, token) -> case. Import hooks and tools INSIDE it (hooks imports review). Unknown case,
     an action other than approve or decline, or a token that fails hmac.compare_digest -> ReviewError(403).
     Status not "pending" -> ReviewError(409): each link works once.
     approve: set status "approved" and save (the hook reads it), then build {"order_id", "amount", "reason":
     f"Approved by a human in {case_id}"}, ask hooks.pre_tool_use("process_refund", that) and only if it allows,
     call tools.process_refund(**that): status "refunded" and its refund_id.
     decline: status "declined", no refund.
     Save, and write one audit line: hooks.audit("HumanReview", "process_refund", {"case_id", "order_id",
     "amount"}, decision=action, status=..., refund_id=...).
2. hooks.py: in pre_tool_use, a process_refund above $500 first calls review.approved_case(order_id, amount)
   (import it inside the function). If it finds a case, allow the call and audit reason "approved by a human in
   CASE-xxxxxx". Otherwise deny as before. One approval pays one refund: after it the case is "refunded".
3. Create review_app.py, a FastAPI app named app, run with uvicorn on 127.0.0.1:8001 when started directly:
   - GET / : a table of all cases: case id, customer, order, amount, status, refund id.
   - GET /cases/{case_id}/{action}?token=... : the page an email button opens. Wrong token: a 403 page; already
     decided: a 409 page. Otherwise show the case and one "Confirm" button, a form that POSTs the token in a hidden
     field "token". It changes nothing: a link alone must never move money.
   - POST /cases/{case_id}/{action} with form field token: call decide() and show "Case CASE-xxxxxx: refunded"
     with the refund id (or "declined"); on ReviewError show its message with e.status as the status code.
```

**Run it in your terminal**, in your project folder. It keeps running: leave it open.

```bash
uv run review_app.py
```

Now go back to the email and click **Approve $780.00**. Your browser opens the confirm page: click **Confirm**. Then click **Approve** in the email a second time.

**Checkpoint.** The first click shows "Approve the refund of $780.00 for Arjun Rao?". Confirm shows `Case CASE-xxxxxx: refunded` and a refund id. The second click says the case was already decided: the link works once. In a second terminal:

```bash
tail -n 3 audit.log
```

(Windows PowerShell: `Get-Content audit.log -Tail 3`.) You see the PreToolUse **allow** with `approved by a human in CASE-xxxxxx`, then the `HumanReview` line with the refund id. The $500 rule never moved: a human's yes is the only way past it.

![Approve opens a confirm page](review-app-approve.png)

## Try it (5 minutes)

- **Decline one.** Run Arjun's message again (a new case, a new email), click **Decline**, then Confirm: no refund.
- **A small refund needs no one.** Mei Lin's $120 lamp is under the limit, so the agent refunds it and no email goes out:

```bash
uv run agent.py "Hi, I'm meilin@example.com. My lamp in ORD-5501 arrived cracked, photo attached. Please refund it."
```

- **See every case** at http://localhost:8001.

## What you should see

From our reference run on 6 Dec 2026 (full output in `sample-output.txt`). Claude's turns in that run were replayed from our recorded live run of 5 Dec 2026, so your wording will differ; the hook, the case, the email and the approval are the same.

```
$ uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, ..."
Turn 3: stop_reason=tool_use
  PreToolUse DENY process_refund({'order_id': 'ORD-5502', 'amount': 780.0, ...}): Policy: refunds above $500 need human approval. ...
Turn 4: stop_reason=tool_use
  Review email sent to you@example.com (Resend id 4d730133-...)
  Review case CASE-9FFB2F opened ($780.00)
...
=== Reply to the customer ===
Thanks, Arjun. Refunds above $500 need a person's approval, so I've passed your $780.00 refund for ORD-5502 to a reviewer. Your case ID is CASE-9FFB2F.

$ uv run review_app.py          # then Approve in the email, then Confirm
Case CASE-9FFB2F: refunded   Refund RF-A4D7DD issued.
Approve clicked again: HTTP 409: Case CASE-9FFB2F was already decided: refunded.

$ tail -n 2 audit.log
{"hook": "PreToolUse", "tool": "process_refund", ..., "decision": "allow", "reason": "approved by a human in CASE-9FFB2F"}
{"hook": "HumanReview", "tool": "process_refund", ..., "decision": "approve", "status": "refunded", "refund_id": "RF-A4D7DD"}
```

![After Confirm](review-app-done.png)

## Run it

| What | Command |
|---|---|
| A customer | `uv run agent.py "your customer message"` |
| The reviewer's app | `uv run review_app.py`, then click a button in the email (all cases: http://localhost:8001) |
| What was decided | `tail -n 20 audit.log` (Windows PowerShell: `Get-Content audit.log -Tail 20`) |
| Lab 36's unit tests | `uv run pytest -q` |

## On the exam

- **A hard rule lives in code (1.4).** The $500 limit is a PreToolUse hook. The approval is a row in `reviews.json` that the hook reads, not a sentence in the prompt that Claude may or may not follow. Claude can't approve its own refund by saying so in the chat.
- **A handoff is structured (1.4).** The reviewer can't see the chat, so the email carries the customer, the order, the amount, Claude's root cause and its recommended action. One click decides.
- **Escalate on a policy exception (5.2).** A refund above the limit is a policy exception: the agent hands over at once instead of retrying. A clear-cut $120 refund is resolved without a human.

## Explain it back (with your trainer)

- **1.** Where is the $500 rule, and why does an approved case get through it? Could Claude approve its own refund by saying so in the chat?
- **2.** Why does the email button open a confirm page instead of approving straight away?
- **3.** What would the reviewer have to do if the email held only "Ticket HS-1A2B: refund request"?

## Troubleshooting

| You see | Fix |
|---|---|
| `ImportError: cannot import name ... (most likely due to a circular import)` | Paste: "hooks.py imports review; import hooks and tools inside review.decide(), and approved_case inside pre_tool_use, not at the top." |
| Resend error `The resend.dev domain is for testing and can only send to your own email address` (or `You can only send testing emails to your own email address`) | `REVIEW_EMAIL` is not your Resend account's email. Copy the email under **Members** at [resend.com/settings/team](https://resend.com/settings/team) into `REVIEW_EMAIL` in `.env`, then run the agent again. A work account and a Gmail inbox are two different addresses to Resend. |
| Resend error about an API key | Check `RESEND_API_KEY` in `.env`: it starts with `re_`, with no quotes or spaces. Lost it? Create a new key at resend.com/api-keys. |
| No email arrives | Read the terminal: `Resend could not send the email (...)` gives Resend's reason, and [resend.com/logs](https://resend.com/logs) shows each attempt with its status (403 = wrong `REVIEW_EMAIL`: see the `resend.dev domain` row). If the terminal says `Review email sent`, check spam. The email is always in `outbox/` too: open it in your browser. |
| `Form data requires "python-multipart"` | Run `uv add python-multipart`. |
| Port 8001 already in use | Stop the other `review_app.py` (Ctrl+C), or paste: "serve review_app on port 8002 and set REVIEW_APP_URL to match." |
| The button opens a page that can't be reached | Start `uv run review_app.py` first: the links point to your own computer. |
| Approve says the link is not valid | The link belongs to one case in your `reviews.json`. If you deleted that file, run the agent again for a new case. |

## How we tested these prompts

On 6 Dec 2026 we pasted Prompts 1 and 2 verbatim, in one conversation per build, into Claude Code 2.1.337 (four builds: three from the Lab 36 project folder, one from the Lab 37 folder with its invoice store) and into Codex 0.174.0 (four builds from the Lab 36 folder). Then our own checker ran each build: Arjun's $780 opens one pending case and no refund, and Claude's reply gives the case id; Resend receives one email, to the reviewer only, from onboarding@resend.dev; the email shows Arjun, ORD-5502 and $780.00 with both links, and a copy is in outbox/; the hook still denies an unapproved $780 refund; the Approve link opens a confirm page and changes nothing; Confirm refunds $780 through the hook and audits it; the used link gets 409 and a forged one 403; a second $780 refund is denied; Decline refunds nothing; Mei Lin's $120 is refunded with no email; Lab 36's unit tests still pass. All 8 builds passed all 13 checks first time, and no coding tool ran agent.py or review_app.py during the prompts (each prompt took 68 to 120 seconds). We also ran two builds with no Resend key and with a key Resend rejects: both saved the case, kept the email in outbox/ and carried on. An earlier round had all four Codex builds lock the case file with fcntl, which does not exist on Windows; Prompt 1 now asks for no file locking. No email left the machine: a local stand-in took Resend's API call. Claude's turns in the checks were replayed from our recorded live run of 5 Dec 2026 by a local stand-in for the Messages API, so the checks test what the prompts build, not Claude's wording; in class every call is live. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific features.
