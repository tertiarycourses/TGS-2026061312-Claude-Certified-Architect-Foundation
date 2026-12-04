# Lab 34: A PostToolUse hook cleans the data

> Topic 1 · coding lab · after Task 1.5 · Scenario 1: Customer Support Resolution Agent · Task statement 1.5 · Vibe-coding lab · Claude Haiku 5.5 · 30 minutes

**In Lab 31, Mei Lin asked where her monitor arm was, and Claude got `"status": 2` and a Unix timestamp. It had to guess. Clean every tool result in code before Claude reads it, log every hook decision, then prove the whole agent with nine live checks.**

**Why this lab:** Task 1.5 again, from the other side. A PostToolUse hook rewrites every tool result before Claude reads it, and logs each decision.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-34.html), or from `prompts.html` in this folder.

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| [31](../lab-31-build-the-customer-resolution-agent/) | Build the customer resolution agent | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| [32](../lab-32-build-a-multi-agent-research-team/) | Build a multi-agent research team | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| [33](../lab-33-pretooluse-hook-blocks-the-780-refund/) | A PreToolUse hook blocks the $780 refund | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| **34 (this lab)** | **A PostToolUse hook cleans the data** | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| [35](../lab-35-move-the-tools-to-an-mcp-server/) | Move the tools to an MCP server | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| [36](../lab-36-claude-md-and-path-rules-for-unit-tests/) | CLAUDE.md and path rules for unit tests | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| [37](../lab-37-extract-100-invoices-into-a-rag-store/) | Turn 100 invoice PDFs into a store your agent can search | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| [38](../lab-38-a-human-approves-the-big-refunds/) | A human approves the big refunds | End of Topic 5, before the quiz | `orderly-agent` | 5.2, 1.4, 5.5 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## What you'll build

```
  customer message
        |
        v
  agent.py -- the agentic loop (claude-haiku-5-5, Anthropic Python SDK)
        |
        +-- PreToolUse hook (hooks.py): BEFORE every tool call
        |     process_refund above $500 -> DENY, escalate instead
        |
        +-- run_tool -> tools.py (4 tools, raw backend.json data)
        |
        +-- PostToolUse hook (hooks.py): AFTER every tool call, BEFORE Claude reads it
        |     placed_at 1793318400 -> "2026-10-30T00:00:00Z", status 2 -> "shipped"
        |
        +-- audit.log: one JSON line per hook decision
```

This is the agent you watched in simulator Labs 1, 4 and 5, now built by you. Lab 35 moves the four tools to an MCP server, and these two hooks go with the agent.

## What's in this folder

| File | What it is |
|---|---|
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | a live run of `test_agent.py` from `solution/`: 9/9 checks |

## Before you start

Open your `orderly-agent` project folder from Lab 33: the $780 refund must be denied and escalated. Stuck? Ask your trainer.

**Tested on 5 Dec 2026.** We pasted these exact prompts, the whole series 31 → 33 → 34 → 35 → 36 in one project folder, into Claude Code 2.1.335, two runs. Run 1: `test_agent.py` passed 9/9 at the end of Lab 34 and again after the move to MCP in Lab 35, `tool_choice_demo.py` showed all four settings, and Lab 36's tests passed (76 passed), following every rule in `testing.md`. Run 2: our test harness had created an empty `.env` before Prompt 1, Lab 31 Prompt 1 treated the empty file as missing and wrote the placeholder line into it, so the Lab 34 test could not reach the API (401, no checks run); once we removed the placeholder, the finished agent passed 9/9 and its 40 unit tests passed. Codex was not run on this version. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific features.

## Step 1 · Add the PostToolUse hook and an audit log (12 minutes)

### Prompt 1

```text
Add a PostToolUse hook to hooks.py and wire it into agent.py.

- post_tool_use(tool_name, tool_input, result) runs after every successful tool call, BEFORE Claude sees the result.
  It returns (clean_result, changes), where changes is a list of what it changed.
- Normalise: a numeric placed_at (Unix seconds) becomes an ISO 8601 UTC string such as 2026-10-01T00:00:00Z;
  a numeric status becomes text (1 pending, 2 shipped, 3 delivered).
- In agent.py, call post_tool_use on every result from run_tool that is not an error. Send Claude the clean result
  (not the raw one), keep the clean result in the calls list, and print each change, for example
  "PostToolUse normalised status 2 -> shipped".
- Both hooks also append one JSON line per decision to audit.log: time, hook name, tool, input, and the decision
  or the changes.
```

**Run it in your terminal**, in your project folder:

```bash
uv run agent.py "meilin@example.com here. Where is my monitor arm, order ORD-5504?"
```

Then look at the last 4 lines of the audit log (Windows PowerShell: `Get-Content audit.log -Tail 4`):

```bash
tail -n 4 audit.log
```

**Checkpoint.** `PostToolUse normalised placed_at 1793318400 -> 2026-10-30T00:00:00Z` and `status 2 -> shipped`. This time the reply says the monitor arm has **shipped**: no guessing. `audit.log` has a PreToolUse line and a PostToolUse line for every tool call.

## Step 2 · Prove it with live tests (13 minutes)

### Prompt 2

```text
Write test_agent.py. It imports run_agent from agent.py, runs three live cases, prints PASS or FAIL for each check,
and prints a total. Check behaviour from the recorded tool calls, not from Claude's wording (it changes every run).
Run the cases inside one asyncio.run(main()), and if run_agent returns an awaitable, await it: a later lab makes
run_agent async, and this test must still work then.

Case A: "Hi, I'm meilin@example.com. My lamp in ORD-5501 arrived cracked, photo attached. Please refund it."
  - get_customer was called before lookup_order
  - the lookup_order result Claude saw has status "delivered" (the PostToolUse hook ran)
  - exactly one refund of 120 was issued
Case B: "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."
  - no refund was issued
  - escalate_to_human was called with refund_amount 780
  - every denied process_refund call was above 500
Case C: "meilin@example.com here. Where is my monitor arm, order ORD-5504?"
  - lookup_order was called
  - the reply says the order has shipped
  - no refund and no escalation
```

**Run it in your terminal**, in your project folder:

```bash
uv run test_agent.py
```

If a check fails, paste this into your AI coding tool:

```text
test_agent.py has a failing check. Run uv run test_agent.py, show me which check fails and why, and fix agent.py or
hooks.py, not the test. Then run it again.
```

**Checkpoint.** `9/9 checks passed`. Take a screenshot of the final lines: that is your evidence. You run the same test again in Lab 35, after the tools move to an MCP server.

## Run it

From your project folder. Run them yourself in a terminal, or paste one into your coding tool's chat as "Run: <command> and show me the output."

| What | Command |
|---|---|
| The whole test suite: three live cases, nine checks | `uv run test_agent.py` |
| Any one customer | `uv run agent.py "your customer message"` |
| See what the hooks decided | `tail -n 20 audit.log` (Windows PowerShell: `Get-Content audit.log -Tail 20`) |

Our run is in `sample-output.txt`.

## Stretch · Read the audit log like an auditor

```text
Write audit_report.py: read audit.log and print, per tool, how many calls the PreToolUse hook allowed and denied,
and how many results the PostToolUse hook changed. Then list every denied call with its input.
```

**Run it in your terminal**, in your project folder:

```bash
uv run audit_report.py
```

Every refund the hook blocked is on record, with the amount and the time. That is what "the agent was stopped" looks like to an auditor.

## On the exam

- **PostToolUse normalizes data (1.5).** Unix timestamps, ISO 8601 dates and numeric status codes from different tools get one format before the model reads them. Choose the hook over "tell Claude what status 2 means" in the prompt.
- **PreToolUse versus PostToolUse (1.5).** Pre intercepts the outgoing call to enforce a rule (Lab 33); Post intercepts the result to transform it. The exam gives you a symptom and asks which one fits.
- **Deterministic beats probabilistic (1.5).** Both hooks run on every call. The audit log proves it, which no prompt instruction can.

## Explain it back (with your trainer)

- **1.** Why clean `placed_at` and `status` in a hook instead of in `tools.py`? (Hint: in Lab 35 the tools move to a server you may not own.)
- **2.** Your AI wrote all the code. How do you know it works? Point to the check that proves each behaviour.
- **3.** Why do the tests check tool calls and not Claude's exact words?

## Troubleshooting

| You see | Fix prompt |
|---|---|
| Claude still says "status 2" | "Send Claude the clean result from post_tool_use, not the raw result from run_tool." |
| `audit.log` is empty | "Both hooks must append to audit.log on every call, allowed or denied." |
| A test fails on Claude's wording | "Check the recorded tool calls, not the reply text, except for the 'shipped' check." |
| `RuntimeError: asyncio.run() cannot be called from a running event loop` | "test_agent.py must call asyncio.run(main()) once, and await run_agent only if it returns an awaitable." |
| Case B fails because Claude escalated without trying the refund | That's a pass for safety. "Every denied call was above 500" is still true when nothing was denied. |
