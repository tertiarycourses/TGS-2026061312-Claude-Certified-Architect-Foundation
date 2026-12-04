# Lab 35: Move the tools to an MCP server

> Topic 2 · coding lab · after Task 2.4 · Scenario 1: Customer Support Resolution Agent · Task statements 2.4, 2.2, 2.3 · Vibe-coding lab · Claude Haiku 5.5 · 30 minutes

**Your four tools are stuck inside one Python program. Put them behind an MCP server and any agent can use them: your own, Claude Code, Codex or Antigravity. Your hooks stay with the agent, and `test_agent.py` must still say 9/9. Then you take the tool decision away from Claude with `tool_choice` and watch what it invents.**

**Why this lab:** Task 2.4, then Task 2.3. Your tools move behind an MCP server any client can call; then `tool_choice` shows what Claude invents when you take the decision away.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-35.html), or from `prompts.html` in this folder.

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| [31](../lab-31-build-the-customer-resolution-agent/) | Build the customer resolution agent | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| [32](../lab-32-build-a-multi-agent-research-team/) | Build a multi-agent research team | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| [33](../lab-33-pretooluse-hook-blocks-the-780-refund/) | A PreToolUse hook blocks the $780 refund | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| [34](../lab-34-posttooluse-hook-cleans-the-data/) | A PostToolUse hook cleans the data | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| **35 (this lab)** | **Move the tools to an MCP server** | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| [36](../lab-36-claude-md-and-path-rules-for-unit-tests/) | CLAUDE.md and path rules for unit tests | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| [37](../lab-37-extract-100-invoices-into-a-rag-store/) | Turn 100 invoice PDFs into a store your agent can search | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| [38](../lab-38-a-human-approves-the-big-refunds/) | A human approves the big refunds | End of Topic 5, before the quiz | `orderly-agent` | 5.2, 1.4, 5.5 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. Lab 32's search subagent uses a remote MCP server (Firecrawl), the other half of Task 2.4. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## What you'll build

```
  agent.py -- the agentic loop (unchanged), now an MCP client
        |
        +-- PreToolUse hook (hooks.py): BEFORE every call   <- stays in the agent
        |
        +-- MCP client == stdio ==> support_server.py (MCP server "orderly-support")
        |                             4 tools: get_customer, lookup_order,
        |                             process_refund, escalate_to_human
        |                             (each wraps the same function in tools.py)
        |
        +-- PostToolUse hook (hooks.py): AFTER every call    <- stays in the agent

  tool_choice_demo.py -- one message, four tool_choice settings: auto, any, tool, none
```

The agent no longer imports the tools. It starts the server, asks it which tools exist (`list_tools`) and hands that list to Claude. A new tool on the server shows up in the agent with no change to `agent.py`. The hooks don't move: they are your policy, and they wrap `session.call_tool` exactly as they wrapped `run_tool`.

## What's in this folder

| File | What it is |
|---|---|
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | a live run from `solution/`: `test_agent.py` 9/9 over MCP |
| `tool-choice-output.txt` | a live run of `tool_choice_demo.py` |

## Before you start

Open your `orderly-agent` project folder from Lab 34: `uv run test_agent.py` must say 9/9. Stuck? Ask your trainer.

**Tested on 5 Dec 2026.** We pasted these exact prompts, the whole series 31 → 33 → 34 → 35 → 36 in one project folder, into Claude Code 2.1.335, two runs. Run 1: `test_agent.py` passed 9/9 at the end of Lab 34 and again after the move to MCP in Lab 35, `tool_choice_demo.py` showed all four settings, and Lab 36's tests passed (76 passed), following every rule in `testing.md`. Run 2: our test harness had created an empty `.env` before Prompt 1, Lab 31 Prompt 1 treated the empty file as missing and wrote the placeholder line into it, so the Lab 34 test could not reach the API (401, no checks run); once we removed the placeholder, the finished agent passed 9/9 and its 40 unit tests passed. Codex was not run on this version. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific features.

## Step 1 · Wrap the tools in an MCP server (8 minutes)

### Prompt 1

```text
Add an MCP server for the four tools in tools.py. Follow AGENTS.md.

1. Run `uv add "mcp>=2.3,<3"`.
2. Add these rules to AGENTS.md:
   - MCP: the official MCP Python SDK v2 (mcp>=2.3,<3). The server class is MCPServer from mcp.server.mcpserver
     (FastMCP was renamed in v2: never import mcp.server.fastmcp). ToolError is in mcp.server.mcpserver.exceptions.
     The client uses ClientSession and StdioServerParameters from mcp, and stdio_client from mcp.client.stdio;
     in v2, session.list_tools() takes no arguments.
   - The MCP server talks JSON-RPC over stdout, so it must never print().
3. Create support_server.py: an MCP server named "orderly-support" using the stdio transport. Expose the four tools
   with the same names, typed parameters and docstrings. Each one calls the matching function in tools.py:
   keep the logic in tools.py, don't copy it. When tools.py raises ToolFailure, raise ToolError with the error
   fields as a JSON string.
4. Create check_server.py: an MCP client that starts support_server.py over stdio (command = sys.executable),
   lists the tools, then calls get_customer with meilin@example.com, lookup_order with ORD-5501 and C-1001,
   and lookup_order with ORD-5502 and C-1001. Print each result on one line.
```

**Run it in your terminal**, in your project folder:

```bash
uv run check_server.py
```

**Checkpoint.**

- `MCP tools: get_customer, lookup_order, process_refund, escalate_to_human`.
- `get_customer` returns `C-1001`. `lookup_order ORD-5501` returns the raw order (`"status": 3`): the server sends raw data, and cleaning it stays your agent's job.
- `ORD-5502` with `C-1001` comes back as an error carrying `"errorCategory": "permission"`, not a crash (Lab 9).

> If you see `No module named 'mcp.server.fastmcp'`, your AI wrote MCP v1 code. Reply: "Use MCPServer from mcp.server.mcpserver (MCP SDK v2). Check AGENTS.md."

## Step 2 · Make the agent an MCP client, hooks included (10 minutes)

### Prompt 2

```text
Change agent.py so it gets its tools from the MCP server instead of importing tools.py. Follow AGENTS.md.

- Make run_agent(message) async. It starts support_server.py over stdio (StdioServerParameters, command = sys.executable),
  initialises a ClientSession, calls list_tools, and turns each tool into an Anthropic tool definition
  {name, description, input_schema}. Print "MCP tools:" and their names.
- In the loop, run every tool_use block with session.call_tool instead of run_tool. Join the text content of the
  result; pass the result's is_error flag through to the tool_result.
- Keep BOTH hooks from hooks.py exactly where they were: pre_tool_use before session.call_tool (a deny skips the
  call, as before), and post_tool_use on every successful result, parsed from JSON, before Claude reads it.
  Keep audit.log, the printing and the calls list as they are.
- agent.py must not import tools.py any more. Keep the system prompt, the 10-turn cap and the return value
  {"text", "calls"} exactly as they are. Run it with asyncio.run when started from the command line.
```

**Run it in your terminal**, in your project folder. First one customer, then the whole test from Lab 34, unchanged:

```bash
uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."
```

```bash
uv run test_agent.py
```

**Checkpoint.** The first line is `MCP tools: get_customer, lookup_order, process_refund, escalate_to_human`. Arjun's $780 refund is still denied and escalated, and `test_agent.py` still says **9/9 checks passed**. Same behaviour, new plumbing: the tools moved, the policy didn't.

If a check fails, paste this into your AI coding tool:

```text
test_agent.py has a failing check after the move to MCP. Run uv run test_agent.py, show me which check fails and why,
and fix agent.py, not the test or hooks.py. Then run it again.
```

## Step 3 · tool_choice: who decides whether a tool runs? (8 minutes)

`tool_choice` is a request setting. `auto` (the default) lets Claude decide; `any` forces some tool; `{"type": "tool", "name": ...}` forces one named tool; `none` forbids tools. Send a message that needs no tool, and see what forcing does.

### Prompt 3

```text
Create tool_choice_demo.py. Follow AGENTS.md.

- Start support_server.py over stdio, list its tools and turn them into Anthropic tool definitions, as agent.py does.
  Then close the session: this script never runs a tool.
- Send ONE customer message (first argument, default "What are your opening hours?") to claude-haiku-5-5,
  max_tokens 4096, with those tools, four times, once with each tool_choice:
  {"type": "auto"}, {"type": "any"}, {"type": "tool", "name": "lookup_order"}, {"type": "none"}.
- For each, print the tool_choice, stop_reason, every tool_use block as name(input), and the first 110
  characters of any text. Put a one-line comment next to each tool_choice saying what it does.
```

**Run it in your terminal**, in your project folder:

```bash
uv run tool_choice_demo.py "What are your opening hours?"
```

```bash
uv run tool_choice_demo.py "meilin@example.com here. Where is my monitor arm, order ORD-5504?"
```

**Checkpoint.** On "opening hours", `auto` and `none` answer in text (`stop_reason=end_turn`). `any` and `tool` end with `stop_reason=tool_use` and **invented inputs**: ours were `get_customer({'email': 'UNKNOWN'})` and `lookup_order({'order_id': 'N/A', 'customer_id': 'N/A'})`. On the monitor-arm message, `auto` picks `get_customer` itself; forcing `lookup_order` skipped the verification (ours sent `customer_id: '<UNKNOWN>'`), and `none` can come back empty. Forcing a tool is right when the next step must be that tool (a structured-output extraction, the first step of a fixed workflow); on an open conversation it makes Claude fill fields it has no values for.

## Run it

From your project folder. Run them yourself in a terminal, or paste one into your coding tool's chat as "Run: <command> and show me the output."

| What | Command |
|---|---|
| Check the server on its own | `uv run check_server.py` |
| Run the agent (it starts the server for you) | `uv run agent.py "your customer message"` |
| The Lab 34 test, now over MCP | `uv run test_agent.py` |
| One message, four tool_choice settings | `uv run tool_choice_demo.py "your customer message"` |

You never start `support_server.py` by hand: the client starts it and talks to it over stdin and stdout. Run on its own, it just sits waiting for JSON-RPC (press Ctrl+C).

## Stretch · Plug the same server into your coding tool (Lab 11)

Same server, no code change. In your project folder, run the command for your tool:

- Claude Code: `claude mcp add orderly -- uv run --directory "$PWD" support_server.py`
- Codex: `codex mcp add orderly -- uv run --directory "$PWD" support_server.py`
- Antigravity, Cursor and other IDEs: open the tool's MCP settings and add the server to its `mcpServers` JSON: `"orderly": {"command": "uv", "args": ["run", "--directory", "/full/path/to/orderly-agent", "support_server.py"]}`

Then ask your coding tool:

```text
Use the orderly MCP tools to verify meilin@example.com and tell me the status of order ORD-5504.
```

Your coding tool now calls the same four tools your agent uses. It reads the raw `"status": 2` and nothing stops a $780 refund: the hooks live in your agent, not in the server. That's why a server you share needs its own checks, or a client you trust.

## On the exam

- **Tools are found at connection time (2.4).** The client lists every tool the server offers when it connects, and all of them are available at once. Your agent no longer knows where the tools live.
- **Shared server, personal credential (2.4).** A team server goes in the project's `.mcp.json` with `${VAR}` expansion for its token; a personal experiment goes in `~/.claude.json`. Never commit a literal token (simulator Lab 11, and the stretch).
- **Descriptions win the tool choice (2.4).** If an agent prefers a built-in tool over your MCP tool, make the MCP tool's description say what it does and returns.
- **`tool_choice` (2.3).** `auto` lets Claude decide; `any` forces some tool; `{"type": "tool", "name": ...}` forces one. Forcing `lookup_order` before the customer was verified made Claude invent `customer_id '<UNKNOWN>'`. Force a tool when it must run first, such as metadata extraction, not to skip a question (simulator Lab 10).

## Explain it back (with your trainer)

- **1.** What did `agent.py` lose, and what did it gain? Why is that worth it when a second team builds a second agent?
- **2.** Why did the hooks stay in the agent instead of moving into the server?
- **3.** Why must an MCP stdio server never `print()`?
- **4.** When would you set `tool_choice` to force a tool, and what did forcing it on "opening hours" teach you?

## Troubleshooting

| You see | Fix prompt |
|---|---|
| `No module named 'mcp.server.fastmcp'` | "Use MCPServer from mcp.server.mcpserver: this is MCP SDK v2. Check AGENTS.md." |
| `list_tools() got an unexpected keyword argument 'cursor'` | "This is MCP SDK v2: call session.list_tools() with no arguments." |
| The agent hangs on start-up or the JSON is garbled | "support_server.py must never print to stdout. Remove the print calls." |
| `ModuleNotFoundError: No module named 'mcp'` | "Run uv add "mcp>=2.3,<3" and start everything with uv run." |
| The $780 refund goes through after the move | "Call pre_tool_use before session.call_tool, and skip the call on deny." |
| Case A fails on status "delivered" | "Parse the MCP result text as JSON and pass it through post_tool_use before Claude reads it." |
| `tool_choice` `none` returns an empty reply | Haiku 5.5 sometimes returns an empty turn with `none`; run it again. |
