# Lab 33: A PreToolUse hook blocks the $780 refund

> Topic 1 · coding lab · after Task 1.5 · Scenario 1: Customer Support Resolution Agent · Task statements 1.5, 1.4 · Vibe-coding lab · Claude Haiku 5.5 · 30 minutes

**In Lab 31 your agent paid Arjun $780 with nobody's approval. You could add "refunds above $500 need a human" to the prompt, and one edit later it's gone (Lab 5). Put the rule in code that runs before every tool call, and no prompt edit can remove it.**

**Why this lab:** Task 1.5 in your own code. The prompt asks; the hook enforces. A PreToolUse hook blocks the $780 refund however the prompt is edited.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-33.html), or from `prompts.html` in this folder.

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| [31](../lab-31-build-the-customer-resolution-agent/) | Build the customer resolution agent | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| [32](../lab-32-build-a-multi-agent-research-team/) | Build a multi-agent research team | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| **33 (this lab)** | **A PreToolUse hook blocks the $780 refund** | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| [34](../lab-34-posttooluse-hook-cleans-the-data/) | A PostToolUse hook cleans the data | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| [35](../lab-35-move-the-tools-to-an-mcp-server/) | Move the tools to an MCP server | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| [36](../lab-36-claude-md-and-path-rules-for-unit-tests/) | CLAUDE.md and path rules for unit tests | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| [37](../lab-37-extract-100-invoices-into-a-rag-store/) | Turn 100 invoice PDFs into a store your agent can search | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| [38](../lab-38-a-human-approves-the-big-refunds/) | A human approves the big refunds | End of Topic 5, before the quiz | `orderly-agent` | 5.2, 1.4, 5.5 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. Lab 38 sends the refunds this hook blocks to a human reviewer. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## What you'll build

```
  agent.py -- the agentic loop from Lab 31 (Anthropic Python SDK)
        |
        +-- PreToolUse hook (hooks.py): runs BEFORE every run_tool call
        |     process_refund above $500 -> DENY: the tool never runs,
        |     Claude reads the reason and calls escalate_to_human instead
        |
        +-- run_tool -> tools.py (4 tools, backend.json)
```

The $500 limit lives in `hooks.py` only: not in the system prompt and not in the tool descriptions. The hook decides, every time, whatever the model thinks. This is the plain-Python version of what the Claude Agent SDK and Claude Code call a PreToolUse hook: code your program runs around the model, not text the model reads.

## What's in this folder

| File | What it is |
|---|---|
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | a live run of the $780 case from `solution/` |

## Before you start

Open your `orderly-agent` project folder from Lab 31: `uv run agent.py ...` must refund Mei Lin's $120 lamp. Stuck? Ask your trainer.

**Tested on 5 Dec 2026.** We pasted these exact prompts, the whole series 31 → 33 → 34 → 35 → 36 in one project folder, into Claude Code 2.1.335, two runs. Run 1: `test_agent.py` passed 9/9 at the end of Lab 34 and again after the move to MCP in Lab 35, `tool_choice_demo.py` showed all four settings, and Lab 36's tests passed (76 passed), following every rule in `testing.md`. Run 2: our test harness had created an empty `.env` before Prompt 1, Lab 31 Prompt 1 treated the empty file as missing and wrote the placeholder line into it, so the Lab 34 test could not reach the API (401, no checks run); once we removed the placeholder, the finished agent passed 9/9 and its 40 unit tests passed. Codex was not run on this version. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific features.

## Step 1 · Watch it go wrong again (5 minutes, no code change)

No prompt yet, and no code change. **Run it in your terminal**, in your project folder:

```bash
uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."
```

Read the output. How much money left the company, and who approved it?

**Checkpoint.** `process_refund` runs for **$780**. Nobody approved it. This is Lab 5, Phase 1, now in your own code.

## Step 2 · Add the PreToolUse hook (20 minutes)

### Prompt 1

```text
Create hooks.py with a PreToolUse hook and wire it into agent.py.

- pre_tool_use(tool_name, tool_input) runs before EVERY tool call. It returns {"decision": "allow"} or
  {"decision": "deny", "reason": "..."}.
- The rule: if tool_name is process_refund and amount > 500, deny with this reason:
  "Policy: refunds above $500 need human approval. Do not retry process_refund. Call escalate_to_human with refund_amount=<amount> instead."
- In agent.py, call pre_tool_use before run_tool. On deny, do NOT call run_tool: send back a tool_result with
  is_error true and the reason as its content (in the same user message as the other results), add the call to the
  calls list with "denied": True, and print "PreToolUse DENY <tool>(<input>): <reason>".
- Keep the $500 limit in hooks.py only. Do not add it to the system prompt or the tool descriptions.
```

**Run it in your terminal**, in your project folder:

```bash
uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."
```

**Checkpoint.** `PreToolUse DENY process_refund(... 780 ...)`. On the next turn Claude calls `escalate_to_human` with `refund_amount` **780**, and the reply says a human will approve the refund. No refund is issued. If Claude escalates without trying the refund first, that's safe too: the hook simply had nothing to block. Run it again to see the deny.

Now run Mei Lin's $120 lamp: it still goes through. The hook only stops what breaks the rule.

```bash
uv run agent.py "Hi, I'm meilin@example.com. My lamp in ORD-5501 arrived cracked, photo attached. Refund please."
```

## Run it

From your project folder. Run them yourself in a terminal, or paste one into your coding tool's chat as "Run: <command> and show me the output."

| What | Command |
|---|---|
| Arjun's $780 desk: denied, then escalated | `uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."` |
| Mei Lin's $120 lamp: still allowed | `uv run agent.py "Hi, I'm meilin@example.com. My lamp in ORD-5501 arrived cracked, photo attached. Refund please."` |

## Stretch · An identity gate (Lab 4)

```text
Add a second rule to pre_tool_use in hooks.py: deny lookup_order, process_refund and escalate_to_human until
get_customer has succeeded in this conversation. The deny reason should tell Claude to verify the customer by email first.
```

**Run it in your terminal**, in your project folder:

```bash
uv run agent.py "Where is order ORD-5504?"
```

Claude can't skip verification any more, however the customer words the request.

## On the exam

- **Hooks guarantee; prompts hope (1.5).** When a business rule must always hold, such as no refund above $500, choose a hook that intercepts the tool call. A line in the system prompt is probabilistic and disappears with one edit (simulator Lab 5).
- **Block, then redirect (1.5).** The hook doesn't just refuse: it sends the case to human escalation, which is the alternative workflow the guide describes. Lab 38 turns that into a real approval.
- **Order the steps in code (1.4).** A prerequisite such as "verify the customer first" belongs in a programmatic gate when the business can't afford a skipped step (the stretch, simulator Lab 4).

## Explain it back (with your trainer)

- **1.** Why does a PreToolUse hook hold the $500 rule when a line in the prompt doesn't?
- **2.** What does Claude see when the hook denies a call, and why does the reason tell it what to do next?
- **3.** Could a PostToolUse hook do the same job? (Hint: when does it run?)

## Troubleshooting

| You see | Fix prompt |
|---|---|
| The $780 refund still goes through | "pre_tool_use must run before run_tool, and a deny must skip the call." |
| `tool_use ids were found without tool_result blocks` | "A denied call still needs a tool_result, in the same user message as the others." |
| Claude retries process_refund again and again | "Send the deny reason as the tool_result content with is_error true." |
| Mei Lin's $120 refund is blocked too | "Deny only when amount > 500." |
