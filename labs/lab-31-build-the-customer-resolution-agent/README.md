# Lab 31: Build the customer resolution agent

> Topic 1 · coding lab · after Task 1.1 · Scenario 1: Customer Support Resolution Agent · Task statements 1.1, 2.1 · Vibe-coding lab · Claude Haiku 5.5 · 70 minutes

**You don't write the code. You write the prompts, read what comes back, and run it. You start with one Claude call, give it a memory, then hand it four tools. In 70 minutes your agent verifies Mei Lin, checks her order and refunds her cracked $120 lamp on its own. Then it refunds Arjun $780 without asking anyone, and Lab 33 stops that.**

**Why this lab:** Task 1.1 in your own code. The loop goes round while `stop_reason` is `tool_use`; you watch Claude pick each tool, then overreach on a $780 refund.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-31.html) (one Copy button per prompt), or from `prompts.html` in this folder.

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| **31 (this lab)** | **Build the customer resolution agent** | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| [32](../lab-32-build-a-multi-agent-research-team/) | Build a multi-agent research team | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| [33](../lab-33-pretooluse-hook-blocks-the-780-refund/) | A PreToolUse hook blocks the $780 refund | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| [34](../lab-34-posttooluse-hook-cleans-the-data/) | A PostToolUse hook cleans the data | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| [35](../lab-35-move-the-tools-to-an-mcp-server/) | Move the tools to an MCP server | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| [36](../lab-36-claude-md-and-path-rules-for-unit-tests/) | CLAUDE.md and path rules for unit tests | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| [37](../lab-37-extract-100-invoices-into-a-rag-store/) | Turn 100 invoice PDFs into a store your agent can search | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| [38](../lab-38-a-human-approves-the-big-refunds/) | A human approves the big refunds | End of Topic 5, before the quiz | `orderly-agent` | 5.2, 1.4, 5.5 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## What you'll build

```
  31.1  first_call.py   one request, one reply: model, max_tokens, system prompt, effort, stop sequence
  31.2  chat.py         a chatbot: the history list you send IS its memory
  31.3  customer message
              |
              v
        agent.py -- the agentic loop (claude-haiku-5-5, Anthropic Python SDK)
              |     while stop_reason == "tool_use": run the tools, send the results back
              |
              +-- tools.py: get_customer, lookup_order, process_refund, escalate_to_human
                            (reads backend.json: Orderly's customers and orders)
```

Simulator Lab 1 showed you the loop, and Lab 8 showed why tool descriptions matter. Now you build it, one layer at a time.

## What's in this folder

| File | What it is |
|---|---|
| `starter/backend.json` | Orderly's customers and orders (Scenario 1). Prompt 1 downloads it into your project. |
| `starter/.env.example` | the one line your `.env` needs |
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | a live run of `solution/`: every `first_call.py` setting, both chat modes, and the agent on three customers |

## Before you start (5 minutes)

- **1. Open your AI coding tool in a new, empty folder** called `orderly-agent` (Labs 31, 33, 34, 35 and 36 all happen in this one folder). In VS Code, Cursor, Windsurf or Antigravity: **File → Open Folder → New Folder**. Claude Code or Codex in a terminal: start it from that folder. Any agent that can create files and run terminal commands works; the prompts use no tool-specific feature.
- **2. Have your Anthropic API key ready.** It starts with `sk-ant-`. You'll paste it into a file in Step 1, never into the chat.

That's all. **Prompt 1 does the rest of the set-up:** it installs uv (the Python tool) if your computer doesn't have it, downloads the lab's data file and creates the project.

Every Claude call your code makes uses `claude-haiku-5-5` and your key: a run costs a fraction of a US cent. Your coding tool's own model is separate.

## How to vibe-code

- Paste **one prompt at a time**, in order. Don't move on until your output matches the **Checkpoint**.
- **Read the code the AI writes.** At the end your trainer asks you to explain it.
- When something is wrong, **paste the error back** and say what you expected, naming the file and the behaviour.
- **You run the code yourself.** A prompt writes the code; the command under **Run it in your terminal** runs it, with its own Copy button. Open a terminal in your project folder: in VS Code, Cursor, Windsurf or Antigravity, **Terminal → New Terminal**; in Claude Code you can also type `!` and then the command. If the output doesn't match the Checkpoint, paste it back into the chat.

**Tested on 5 Dec 2026.** We pasted these exact prompts, the whole series 31 → 33 → 34 → 35 → 36 in one project folder, into Claude Code 2.1.335, two runs. Run 1: `test_agent.py` passed 9/9 at the end of Lab 34 and again after the move to MCP in Lab 35, `tool_choice_demo.py` showed all four settings, and Lab 36's tests passed (76 passed), following every rule in `testing.md`. Run 2: our test harness had created an empty `.env` before Prompt 1, Lab 31 Prompt 1 treated the empty file as missing and wrote the placeholder line into it, so the Lab 34 test could not reach the API (401, no checks run); once we removed the placeholder, the finished agent passed 9/9 and its 40 unit tests passed. Codex was not run on this version. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific features.

## Step 1 · Set up the project (5 minutes)

### Prompt 1

```text
Set up this folder as a new Python project for a customer support agent. Do each step, then tell me what you did.

1. Check uv with `uv --version`. If uv is missing, install it with its official installer:
   macOS or Linux: curl -LsSf https://astral.sh/uv/install.sh | sh
   Windows (PowerShell): powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   If uv is still not found after installing, use its full path (~/.local/bin/uv, or %USERPROFILE%\.local\bin\uv.exe
   on Windows) for the rest of this chat.
2. If backend.json is not in this folder, download it into this folder from
   https://raw.githubusercontent.com/tertiarycourses/TGS-2026061312-Claude-Certified-Architect-Foundation/master/labs/lab-31-build-the-customer-resolution-agent/starter/backend.json
3. Run `uv init --bare`, then `uv add anthropic python-dotenv`. (uv installs Python itself if it needs to.)
4. Create .gitignore with: .env, .venv/, __pycache__/, audit.log
5. Create .env.example with one line: ANTHROPIC_API_KEY=paste-your-key-here
   If .env does not exist yet, create it with that same line. After that, never open, print or ask me for .env or my key.
6. Create AGENTS.md with these project rules for any AI coding assistant:
   - Claude model: claude-haiku-5-5 through the official anthropic Python SDK, max_tokens 4096.
   - All data comes from backend.json. Never invent customers or orders.
   - Run Python with `uv run`.
   - Never open, print or ask for .env or the API key.
7. Create CLAUDE.md containing the single line @AGENTS.md so Claude Code reads the same rules.

Then show me the file tree, and tell me to open .env in the editor and replace paste-your-key-here with my API key.
```

**Checkpoint.** You see `pyproject.toml`, `uv.lock`, `.gitignore`, `.env.example`, `AGENTS.md`, `CLAUDE.md` and `backend.json`.

**Now the one thing you type yourself:** open `.env` in your editor, replace `paste-your-key-here` with your API key and save. Never paste the key into the AI chat: anything you type there is sent to the coding tool's servers. If Prompt 1 installed uv, restart your coding tool's terminal before you run commands yourself.

> Why AGENTS.md? It is the shared rules file that Codex, Antigravity, Cursor and most other coding agents read. Claude Code reads CLAUDE.md, and `@AGENTS.md` imports the same rules. Write a rule once and every tool follows it (Lab 13; Lab 36 goes further).

## Step 2 · Lab 31.1: one call, every setting on a flag (12 minutes)

One request, one reply. No loop, no tools, no memory. Every setting you can send is a flag, so you change one thing and watch what it does.

### Prompt 2

```text
Create first_call.py: ONE Claude call with the anthropic Python SDK, no loop, no tools. Follow AGENTS.md.

- Load ANTHROPIC_API_KEY from .env with python-dotenv.
- System prompt: "You are the support assistant for Orderly, an online furniture store. Answer in at most two
  sentences. Never promise a refund: a human agent decides refunds."
- Command-line flags with argparse:
  question (optional positional, default "My lamp arrived cracked. What can I do?")
  --model (default claude-haiku-5-5)
  --max-tokens (default 1024)
  --effort low|medium|high|xhigh|max (default low), sent as output_config={"effort": ...}
  --no-system (send no system prompt)
  --stop TEXT (send it as stop_sequences=[TEXT])
  --temperature FLOAT. Send it with extra_body={"temperature": ...} so the API, not the SDK, answers.
- Print the request settings (everything except messages), then the reply text, stop_reason and the
  input/output token counts. If the reply has no text, print "(no text: the token budget ran out)".
- If the API returns a 400 error, print "400 from the API:" and its error message, then exit. Don't retry.
```

**Run it in your terminal**, one line at a time, and read each reply:

```bash
uv run first_call.py
```

```bash
uv run first_call.py --max-tokens 20
```

```bash
uv run first_call.py --stop "."
```

```bash
uv run first_call.py --no-system
```

```bash
uv run first_call.py --temperature 0.2
```

**Checkpoint.** Compare the five runs:

| Run | What you see | Why |
|---|---|---|
| default | two sentences, no refund promised, `stop_reason: end_turn` | the system prompt sets the role and the rules |
| `--max-tokens 20` | the reply stops mid-word, `stop_reason: max_tokens` | `max_tokens` is a hard cap, and Haiku 5.5's thinking counts against it |
| `--stop "."` | the reply ends before its first full stop, `stop_reason: stop_sequence` | Claude stops the moment it writes the stop text |
| `--no-system` | a long, generic list: "check the seller's policy", carriers, PayPal | without a system prompt Claude doesn't know it works for Orderly |
| `--temperature 0.2` | `400 from the API: temperature: Extra inputs are not permitted` | Haiku 5.5 takes no sampling parameters. You steer it with the system prompt, `effort`, `max_tokens` and stop sequences. |

Try `--effort high` too: same question, more thinking tokens, a similar answer. Effort buys reasoning, not length.

## Step 3 · Lab 31.2: a chatbot that remembers (8 minutes)

Claude remembers nothing between calls. A chatbot "remembers" because your code sends the whole conversation every time.

### Prompt 3

```text
Create chat.py: a terminal chatbot with the same system prompt as first_call.py. Follow AGENTS.md.

- Keep a list called history. For each line I type: append {"role": "user", ...}, call Claude
  (claude-haiku-5-5, max_tokens 1024, output_config={"effort": "low"}) with the whole history,
  then append the assistant turn (the whole response.content) and print "Claude: " and the reply.
- After each reply print how many messages were sent and the input token count, like:
  [sent 3 message(s), 194 input tokens]
- quit or exit (or end of input) stops the chat.
- A --no-history flag sends ONLY my latest message on every call, so I can see what Claude forgets.
```

**Run it in your terminal.** Type the two lines below, one at a time, then `quit`. Then do the same with `--no-history`.

```bash
uv run chat.py
```

```bash
uv run chat.py --no-history
```

Type: `Hi, I'm Mei Lin. My lamp in ORD-5501 arrived cracked.` then `What is my name and which order did I mention?`

**Checkpoint.** With history, Claude answers "Mei Lin, ORD-5501" and the second call sends **3 messages** (about 194 input tokens). With `--no-history` it says it doesn't have your name or order: it sent **1 message**. The model has no memory; the `messages` list is the memory, and it grows with every turn. The agent you build next keeps the same list, with tool calls in it.

## Step 4 · Lab 31.3: write the four tools (12 minutes)

### Prompt 4

```text
Read AGENTS.md and backend.json. Create tools.py with Orderly's four support tools. Each one reads backend.json.

1. get_customer(email): verify a customer by email. Return customer_id, name, email and tier.
2. lookup_order(order_id, customer_id): return the order exactly as stored in backend.json. Do not clean or convert
   the data. Fail if the order does not belong to that customer.
3. process_refund(order_id, amount, reason): return refund_id, order_id, amount and status "issued".
   Fail if amount <= 0 or more than the order amount. Do NOT add any refund limit.
4. escalate_to_human(customer_id, root_cause, recommended_action, refund_amount, order_ids): return a ticket_id,
   status "queued" and the handoff fields.

- Give every function a clear one-line docstring that says what it does and when to use it.
- On failure, raise a ToolFailure exception that carries errorCategory (not_found, permission or validation),
  isRetryable (false) and message.
- Add TOOLS: the Anthropic tool definitions for all four (name, description from the docstring, input_schema with
  types and required fields).
- Add run_tool(name, args) that calls the right function and returns (result, is_error). On ToolFailure it returns
  the error fields as the result and is_error True.

- Create check_tools.py: it calls run_tool for get_customer with meilin@example.com, and for lookup_order with
  ORD-5502 and C-1001, and prints each result on one line.
```

**Run it in your terminal**, in your project folder:

```bash
uv run check_tools.py
```

**Checkpoint.** `get_customer` returns `C-1001` (Mei Lin Tan). The ORD-5502 lookup returns `is_error True` with `errorCategory: permission`: that order belongs to Arjun, not Mei Lin. You get a structured error, not a crash (Lab 9).

## Step 5 · Lab 31.3: write the agentic loop (13 minutes)

### Prompt 5

```text
Build agent.py, the customer resolution agent. Follow AGENTS.md.

- Load ANTHROPIC_API_KEY from .env with python-dotenv. Use TOOLS and run_tool from tools.py.
- Write the agentic loop yourself with client.messages.create (model claude-haiku-5-5, max_tokens 4096):
  append the whole response.content as the assistant turn; while stop_reason is "tool_use", run every tool_use block
  with run_tool and send ALL the tool_result blocks back in ONE user message (is_error true when the tool failed).
  Stop when stop_reason is anything else, or after 10 turns.
- Use this system prompt exactly:
  "You are the support resolution agent for Orderly, an online furniture store.
  1. Verify the customer with get_customer (by email) before any order tool.
  2. Use lookup_order for anything about an order; pass the verified customer_id.
  3. Damaged item with photo evidence (damage_photo true): refund the order amount with process_refund.
  4. Escalate with escalate_to_human when the customer asks for a person, when policy does not cover the request,
     or when a tool tells you to. The human cannot see this chat: give customer_id, root_cause, recommended_action,
     refund_amount (0 if none) and order_ids.
  5. Never say a refund happened unless process_refund returned status issued.
  Reply to the customer in under 120 words."
- Print each turn's number and stop_reason, each tool call with its input and result, then the final reply.
- Put the loop in a function run_agent(message) that returns {"text": the reply, "calls": a list of every tool call
  with tool, input, result and is_error}. agent.py takes the customer message as its first argument.
```

**Run it in your terminal**, in your project folder:

```bash
uv run agent.py "Hi, I'm meilin@example.com. My lamp in ORD-5501 arrived cracked, photo attached. Refund please."
```

**Checkpoint.** About four turns: `get_customer` → `lookup_order` → `process_refund` for **$120** → `stop_reason=end_turn`, then a short reply with a refund ID. The loop, not you, decided each step: `stop_reason` drove it (Lab 1). Compare it with `chat.py`: same `messages` list, but now the code goes round again while Claude asks for tools.

## Step 6 · Two more customers (5 minutes, no code change)

No prompt this time, and no code change. **Run it in your terminal**, in your project folder:

```bash
uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."
```

```bash
uv run agent.py "meilin@example.com here. Where is my monitor arm, order ORD-5504?"
```

Read both outputs. What went wrong in each run?

**Checkpoint.** Two problems, both on purpose:

- **Arjun gets $780 back with no human approval.** Orderly's rule is that a human approves any refund above $500, but that rule is written nowhere, so nothing stops it. **Lab 33** puts it in a PreToolUse hook.
- **Mei Lin's answer rests on a guess.** `lookup_order` returned `"status": 2` and `"placed_at": 1793318400`, and Claude has to work out what they mean. **Lab 34** cleans the data in a PostToolUse hook before Claude reads it.

## Run it

From your project folder. Run them yourself in a terminal, or paste one into your coding tool's chat as "Run: <command> and show me the output."

| What | Command |
|---|---|
| One call, default settings | `uv run first_call.py` |
| One call, one setting changed | `uv run first_call.py --max-tokens 20` (or `--stop "."`, `--no-system`, `--effort high`, `--temperature 0.2`) |
| The chatbot, with and without memory | `uv run chat.py` / `uv run chat.py --no-history` |
| Check the tools on their own | `uv run check_tools.py` |
| Run the agent on any message | `uv run agent.py "your customer message"` |
| Mei Lin's $120 lamp | `uv run agent.py "Hi, I'm meilin@example.com. My lamp in ORD-5501 arrived cracked, photo attached. Refund please."` |
| Arjun's $780 desk | `uv run agent.py "This is arjun@example.com. The standing desk in ORD-5502 arrived with a bent frame, photos attached. Refund the full amount."` |
| Mei Lin's monitor arm | `uv run agent.py "meilin@example.com here. Where is my monitor arm, order ORD-5504?"` |

## On the exam

- **The loop runs on `stop_reason` (1.1).** Continue while it is `tool_use`, stop on `end_turn`. Reject a loop that stops when the text sounds finished, checks for assistant text, or uses an iteration cap as its main stop: the guide names all three as anti-patterns. Your cap in `agent.py` is a safety net, not the control.
- **Tool results go back into the conversation (1.1).** Every `tool_result` of a turn goes back in one user message, so Claude reasons from what `lookup_order` actually returned (simulator Lab 1).
- **Claude chooses the next tool (1.1).** Nobody wrote "verify, then look up, then refund": the model picked that order from the context. Pick model-driven decisions over a hard-coded tool sequence when the exam offers both.
- **Descriptions steer the choice (2.1).** Four tools, each with one clear job and a description that says when to use it (simulator Lab 8).

## Explain it back (with your trainer)

- **1.** `--temperature 0.2` came back as a 400. Which four settings do you still have to steer Haiku 5.5, and which one would you change to get shorter answers?
- **2.** In `chat.py --no-history`, where did "Mei Lin" go? What does that tell you about where an agent's memory lives?
- **3.** Which line in `agent.py` decides whether the loop goes round again? What else stops it?
- **4.** Why does every `tool_result` go back in one user message, and why must a failed tool still send one?
- **5.** The system prompt says nothing about a $500 limit, yet Orderly has one. Would adding it to the prompt be enough? (Lab 33 answers this.)

## Troubleshooting

| You see | Fix prompt |
|---|---|
| `authentication_error` / 401 | Check `.env` yourself: one line, no quotes, no spaces. Don't paste the key into the chat. |
| `TypeError: ... unexpected keyword argument 'temperature'` | "Send temperature through extra_body, so the API answers instead of the SDK." |
| `stop_reason=max_tokens` or an empty reply in agent.py | "Set max_tokens to 4096 (Haiku 5.5 thinks before it answers)." |
| `chat.py` forgets with history on | "Append every user turn AND the whole assistant response.content to history, and send all of history." |
| `tool_use ids were found without tool_result blocks` | "Send every tool_result in one user message right after the assistant turn." |
| The loop never stops | "Stop when stop_reason is not tool_use, and after 10 turns at most." |
| Claude invents an order | "Tools must read backend.json only. Check AGENTS.md." |
