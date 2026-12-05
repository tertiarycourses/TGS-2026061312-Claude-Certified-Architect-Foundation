# Lab 32: Build a multi-agent research team

> Topic 1 · coding lab · after Task 1.2 · Multi-Agent Research System · Task statements 1.2, 1.3, 5.3 (and 2.4: a remote MCP server) · Vibe-coding lab · Claude Haiku 5.5 · 45 minutes

**Be the manager of your own AI research department, on any topic: "AI impact on the healthcare industry", "market research on one-person companies", your own business question. You build it in four steps: the project, the tools (one of them comes from Firecrawl's MCP server), the subagents that use them, and the coordinator that plans and delegates. Then you swap in the narrow plan from the exam scenario and watch every agent succeed while the report misses half the topic.**

**Why this lab:** Task 1.2 in your own code. The coordinator's plan decides what gets researched: with the narrow plan every subagent succeeds and the report still misses three sectors.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-32.html) (one Copy button per prompt), or from `prompts.html` in this folder. Get your Firecrawl key with [this step-by-step page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/firecrawl-key.html).

This is a **new project**, not the Orderly agent from Labs 31, 33, 34, 35 and 36. Make a fresh folder for it. A 5-question topic quiz on the LMS ends each topic.

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| [31](../lab-31-build-the-customer-resolution-agent/) | Build the customer resolution agent | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| **32 (this lab)** | **Build a multi-agent research team** | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| [33](../lab-33-pretooluse-hook-blocks-the-780-refund/) | A PreToolUse hook blocks the $780 refund | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| [34](../lab-34-posttooluse-hook-cleans-the-data/) | A PostToolUse hook cleans the data | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| [35](../lab-35-move-the-tools-to-an-mcp-server/) | Move the tools to an MCP server | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| [36](../lab-36-claude-md-and-path-rules-for-unit-tests/) | CLAUDE.md and path rules for unit tests | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| [37](../lab-37-extract-100-invoices-into-a-rag-store/) | Turn 100 invoice PDFs into a store your agent can search | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| [38](../lab-38-a-human-approves-the-big-refunds/) | A human approves the big refunds | End of Topic 5, before the quiz | `orderly-agent` | 5.2, 1.4, 5.5 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## What you'll build

```
  Step 1  the project          uv, .env with your two keys, AGENTS.md
  Step 2  tools.py             the team's tools:
                                 firecrawl_search  <- from Firecrawl's MCP server (you don't write it)
                                 save_report       <- yours: writes report.md
  Step 3  agents.py            the subagents, each with ONLY its own tool:
                                 search  -> firecrawl_search
                                 writer  -> save_report
  Step 4  coordinator.py       plans and delegates; it has no tools of its own but "delegate"

  uv run coordinator.py "AI impact on the healthcare industry"
     turn 1:  search  search  search  search  search    <- one per area, all at once
     turn 2:  writer  <- every finding and URL pasted into its task
     turn 3:  a two-sentence summary;  report.md has a source URL for every claim
```

Three short Python files, about 180 lines in all. The simulator labs showed you the failures this team avoids: Lab 2 (a narrow plan), Lab 3 (searches that ran one by one) and Lab 27 (a failed search hidden as success).

## What's in this folder

| File | What it is |
|---|---|
| `starter/.env.example` | the two lines your `.env` needs |
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | our runs of `solution/`: a research run, the narrow plan, then rule 1's plan for the same topic |

## Before you start (5 minutes)

- **1. Open your AI coding tool in a new, empty folder** called `research-team` (a new folder, not `orderly-agent`). In VS Code, Cursor, Windsurf or Antigravity: **File → Open Folder → New Folder**. Claude Code or Codex in a terminal: start it from that folder. Any agent that can create files and run terminal commands works; the prompts use no tool-specific feature.
- **2. Have your Anthropic API key ready.** It starts with `sk-ant-`.
- **3. Get your own free Firecrawl API key** (next section). It starts with `fc-`. Every learner signs up for their own key; nobody shares one.

You paste both keys into a file in Step 1, never into the chat. **Prompt 1 does the rest of the set-up:** it installs uv (the Python tool) if your computer doesn't have it and creates the project.

## Get your Firecrawl API key (3 minutes)

[Firecrawl](https://www.firecrawl.dev) runs web search for AI agents, and it publishes an MCP server your search agent can connect to. Step by step: [firecrawl-key.html](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/firecrawl-key.html).

1. Go to [firecrawl.dev](https://www.firecrawl.dev) and sign up for a free account.
2. Open the dashboard's **API Keys** page: [firecrawl.dev/app/api-keys](https://www.firecrawl.dev/app/api-keys).
3. Copy your key. It looks like `fc-` followed by letters and digits.
4. Keep it for Step 1: you paste it into `.env` as `FIRECRAWL_API_KEY=fc-...` yourself, in the editor, **never into the AI chat**.

**What it costs: nothing.** The free plan gives 1,000 credits every month, refreshed monthly, with no credit card. A search costs 2 credits per 10 results. One research run in this lab makes about 8 to 12 searches of at most 5 results: roughly 20 credits, so the whole lab uses about 100. (Checked on firecrawl.dev/pricing and docs.firecrawl.dev on 5 Dec 2026.)

**Cost on the Anthropic side.** One research run makes about ten `claude-haiku-5-5` calls: a few US cents.

**You run the code yourself.** A prompt writes the code; the command under **Run it in your terminal** runs it, with its own Copy button. Open a terminal in your project folder: in VS Code, Cursor, Windsurf or Antigravity, **Terminal → New Terminal**; in Claude Code you can also type `!` and then the command. The coding tool doesn't run the research itself: a run takes about a minute and calls Claude and Firecrawl many times, so you start it when you're ready to watch. If the output doesn't match the Checkpoint, paste it back into the chat.

**Tested on 5 Dec 2026.** We pasted Prompts 1 to 4 into Claude Code 2.1.335 four times and Codex 0.172.0 four times, each in a fresh folder, then ran our 11 checks on what they built: the search tool comes from Firecrawl's server, each subagent uses only its own tool, the coordinator's first turn sends four or more searches at once, one writer task carries the findings and their URLs, report.md cites at least three sources, and with the narrow plan exactly three searches run and none is about music, writing or film. All eight builds passed all 11 checks first time, and no coding tool started a research run during the prompts (each prompt took 29 to 95 seconds). An earlier round, before Prompt 2 said the tool's schema is a plain dict, had one Codex build crash at Step 2, where your own uv run tools.py would show it. The test machine had no Firecrawl key, so firecrawl_search was served by a local test server that offers Firecrawl's own tool definition and replays real search results we recorded that day; every Claude call was live, and in class every search is live too. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific features.

## Step 1 · Create the environment (5 minutes)

### Prompt 1

```text
Set up this folder as a new Python project for a multi-agent research team. Do each step, then tell me what you did.

1. Check uv with `uv --version`. If uv is missing, install it with its official installer:
   macOS or Linux: curl -LsSf https://astral.sh/uv/install.sh | sh
   Windows (PowerShell): powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   If uv is still not found after installing, use its full path (~/.local/bin/uv, or %USERPROFILE%\.local\bin\uv.exe
   on Windows) for the rest of this chat.
2. Run `uv init --bare`, then `uv add anthropic python-dotenv "mcp>=2.3,<3"`. (uv installs Python itself if it needs to.)
3. Create .gitignore with: .env, .venv/, __pycache__/, report.md
4. Create .env.example with two lines:
   ANTHROPIC_API_KEY=paste-your-key-here
   FIRECRAWL_API_KEY=paste-your-firecrawl-key-here
   If .env does not exist yet, create it with those same two lines. After that, never open, print or ask me for .env
   or my keys.
5. Create AGENTS.md with these project rules for any AI coding assistant:
   - Claude model: claude-haiku-5-5 through the official anthropic Python SDK. Read a reply's text by joining its
     text blocks (Claude may think first), never content[0].text.
   - Keep every file short and plain, like a teaching example: top to bottom, a short comment on the key lines.
   - Run Python with `uv run`. Never open, print or ask for .env or the API keys.
   - Don't run tools.py, agents.py or coordinator.py yourself: they call Claude and Firecrawl, and the user runs them.
     To check your code, only import it: uv run python -c "import <module>".
   - MCP: the official MCP Python SDK v2 (mcp>=2.3,<3). Firecrawl is a remote MCP server at
     https://mcp.firecrawl.dev/v2/mcp: connect with streamable_http_client from mcp.client.streamable_http, passing
     http_client=create_mcp_http_client(headers={"Authorization": "Bearer <FIRECRAWL_API_KEY>"}). The key comes
     from .env. Never print it.
6. Create CLAUDE.md containing the single line @AGENTS.md so Claude Code reads the same rules.

Then show me the file tree, and tell me to open .env in the editor and paste my two keys.
```

**Checkpoint.** You see `pyproject.toml`, `uv.lock`, `.gitignore`, `.env.example`, `AGENTS.md` and `CLAUDE.md`.

**Now the one thing you type yourself:** open `.env` in your editor, replace `paste-your-key-here` with your Anthropic key and `paste-your-firecrawl-key-here` with your Firecrawl key, and save. Never paste a key into the AI chat: anything you type there is sent to the coding tool's servers. If Prompt 1 installed uv, restart your coding tool's terminal before you run commands yourself.

## Step 2 · Create the tools, including Firecrawl's MCP tool (7 minutes)

The team has two tools. You don't write `firecrawl_search`: your code asks Firecrawl's MCP server for it, and the server sends its name, description and input schema over the network, exactly as your coding tool gets tools from an MCP server. You write the other one, `save_report`, yourself.

### Prompt 2

```text
Create tools.py with the research team's two tools. Follow AGENTS.md.

- firecrawl_search comes from Firecrawl's remote MCP server: don't write the tool, ask the server for it.
  - URL = "https://mcp.firecrawl.dev/v2/mcp".
  - One async helper, ask_firecrawl(method, *args): read FIRECRAWL_API_KEY from .env; if it doesn't start with "fc-",
    stop with SystemExit("FIRECRAWL_API_KEY is missing: put FIRECRAWL_API_KEY=fc-... in .env yourself."). Then open
    create_mcp_http_client(headers={"Authorization": f"Bearer {key}"}) as http, streamable_http_client(URL,
    http_client=http) as (read, write), ClientSession(read, write) as session; await session.initialize(); and
    return await getattr(session, method)(*args).
  - firecrawl_tool(): list the server's tools (asyncio.run) and return firecrawl_search as an Anthropic tool
    definition {name, description, input_schema}, copied from the server (in MCP SDK v2 tool.input_schema is already a
    plain dict: use it as it is).
- save_report is ours: SAVE_REPORT is its tool definition, one string input "markdown", description "Save the
  finished research report as report.md."
- run_tool(name, args) runs one tool call and returns (result text, is_error):
  firecrawl_search: cap args["limit"] at 5, call ask_firecrawl("call_tool", "firecrawl_search", args) and return the
  text of the result, cut to 8,000 characters, with the result's is_error. save_report: write args["markdown"] to
  report.md and return "saved report.md". If anything raises, return the error message with is_error True, so the
  agent hears about the failure.
- When tools.py is run directly: print "Tool from Firecrawl's server:" and the name from firecrawl_tool(), then search
  "AI adoption in music production survey 2026" with limit 3 and print is_error and the first 1,500 characters of the
  result.
```

**Run it in your terminal**, in your project folder:

```bash
uv run tools.py
```

**Checkpoint.** `Tool from Firecrawl's server: firecrawl_search`, then `is_error: False` and the search result: JSON with three real web results, each with a `url`, a `title` and a `description`. If you see `FIRECRAWL_API_KEY is missing`, check `.env` yourself (no quotes, no spaces).

## Step 3 · Create the subagents and assign their tools (7 minutes)

Each subagent is its own small agent: a system prompt, a short list of tools, and a fresh conversation that holds only its task. The search agent can search but can't write files; the writer can save the report but can't search.

### Prompt 3

```text
Create agents.py with the team's two subagents and one function that runs either of them. Follow AGENTS.md.

- AGENTS maps each subagent to its tools and its system prompt. Use these exactly:
  "search": tools ["firecrawl_search"], system:
    "You are a web-search agent. Research only the area in your task, with at most two firecrawl_search calls
    (limit 5). Reply with up to four findings, one line each: the claim with its number, then the source URL copied
    exactly. Then a line 'Gaps:' listing any search that failed or found nothing. Never invent a source, URL or number."
  "writer": tools ["save_report"], system:
    "You are a report writer. Using ONLY the findings in your task, write a short markdown report: a title, a summary
    under 80 words, one bullet per finding with its source URL, and a 'Gaps' section. Always save the whole report by
    calling save_report: never reply with the report as text. After saving, reply 'Saved report.md'."
- run_subagent(agent, task): a FRESH conversation whose only user message is the task text: the subagent knows nothing
  else. Give it only its own tools: firecrawl_tool() for firecrawl_search, SAVE_REPORT for save_report.
  A short agentic loop, like Lab 31: claude-haiku-5-5, max_tokens 16000. While stop_reason is "tool_use", run each tool
  call with run_tool (refuse any tool that is not in the agent's list), and send all the tool_result blocks back in ONE
  user message, each with its is_error. Stop after 6 turns. Return {"agent", "task", "text": the final reply's text
  (or "(stopped: <stop_reason>)" if it has none), "calls": each tool call's tool, input and is_error}.
- When agents.py is run directly (uv run agents.py <agent> "<task>"): print each tool call, then the final text.
```

**Run it in your terminal**, in your project folder:

```bash
uv run agents.py search "Research how AI is changing medical imaging."
```

**Checkpoint.** One or two `firecrawl_search` lines marked `ok`, then up to four findings, each with a real URL from its own search, and a `Gaps:` line. The agent had exactly one tool, and that tool came from Firecrawl's server.

## Step 4 · Create the coordinator (8 minutes)

The coordinator is an agent too, with one tool: `delegate`. It never searches or writes. **Rule 1 of its system prompt is its task decomposition**: it decides which areas the search agents get, so it decides what the report can cover. The rule says *how* to plan, not *what* to plan, so it works on any topic.

### Prompt 4

```text
Create coordinator.py, the coordinator. It never searches or writes the report itself: it delegates to the subagents
in agents.py. Follow AGENTS.md.

- Rule 1, the plan, in its own constant, exactly:
  RULE_1 = "1. First list the four to six distinct areas the topic spans (sectors, segments or questions). Send one search task per area."
- SYSTEM is this system prompt exactly, with RULE_1 in place of {RULE_1}:
  "You lead a research team. You never search or write the report yourself: you delegate.
  {RULE_1}
  2. Send all the search tasks in ONE turn: they run in parallel.
  3. A subagent sees only its task text, so put everything it needs in the task.
  4. When the searches are back, send ONE writer task: the topic, plus every finding with its URL and every gap, pasted in.
  5. Then tell the user in two sentences what the report covers."
- One tool, "delegate": input {agent: "search" or "writer" (enum), task: string}. Description: "Give one task to a
  subagent: 'search' (web search on one area) or 'writer' (writes and saves the report from the findings you paste
  in). It sees ONLY the task text."
- run_research(topic): the coordinator's own agentic loop (claude-haiku-5-5, max_tokens 8000, at most 6 turns), first
  user message "Research topic: <topic>". Run ALL the delegate calls of one turn AT THE SAME TIME with a
  ThreadPoolExecutor, then send every subagent's final text back as tool_result blocks in ONE user message. If a
  subagent raises an error (a 429 rate limit, say), send its error message as that tool_result with is_error true
  instead of stopping the run: the coordinator decides what to do about the gap. Print each
  turn's number of delegations; each delegation's agent, the first 70 characters of its task and its tool calls (ok or
  ERROR); and how many seconds the turn's subagents took. When the coordinator stops, print its final text. Return
  every delegation: run_subagent's dict plus its "turn".
- When coordinator.py is run directly: the topic is its first argument; with none, ask "What should the team research? ".

Don't run coordinator.py or run_research yourself, not even to test it: one research run makes about ten Claude calls
and live searches and takes about a minute. I run it in the next step.
```

**Checkpoint.** `coordinator.py` exists with `RULE_1`, `SYSTEM`, the `delegate` tool and `run_research`, and your coding tool did **not** start a research run.

## Step 5 · Research anything (5 minutes)

**Run it in your terminal**, in your project folder:

```bash
uv run coordinator.py "AI impact on the healthcare industry"
```

**Checkpoint.** `Turn 1: 4 to 6 delegation(s)`: one search agent per area your coordinator picked (for example diagnostics, drug discovery, administration, workforce, regulation), each with one or two `firecrawl_search ok`. They finish in roughly the time of the slowest one, not the sum (Lab 3). `Turn 2: 1 delegation(s)`: the writer, `[save_report ok]`. Then the two-sentence summary, about a minute after you started. Open `report.md`: every finding carries a real URL from this run's searches, and a **Gaps** section says what the team couldn't find.

Now your own topic. Type it after the command, or run the command on its own and the team asks you:

```bash
uv run coordinator.py
```

## Step 6 · Why rule 1 matters: the exam scenario (5 minutes)

The exam's multi-agent research scenario describes a coordinator whose report on "the impact of AI on creative industries" covers only visual arts, although every subagent completed its task. The coordinator had split the topic into three subtasks: digital art, graphic design and photography. Try that plan in your own team.

1. In `coordinator.py`, change the text of `RULE_1` yourself, in the editor, to:
   `1. Split the topic into three search tasks: AI in digital art creation; AI in graphic design; AI in photography.`
2. Run it:

```bash
uv run coordinator.py "Impact of AI on creative industries"
```

3. Open `report.md`. Every search agent succeeded, the writer saved the report, and it never mentions music, writing or film. Then put `RULE_1` back and run the same command again: now the search tasks name music, writing and film too.

| Agent | Did it fail? | What the narrow run shows |
|---|---|---|
| Search agents | No | Each searched its own subtask well. None of them was given music, writing or film. |
| Writer | No | It wrote up every finding it was given. It can't add music it never received. |
| **Coordinator** | **Yes** | It split "creative industries" into three visual-arts subtasks. That split decided everything after it. |

**Where the fix goes: the coordinator's system prompt.** The coordinator decides the subtasks from two inputs: the topic and its system prompt. The topic was already broad, so the narrowing came from **rule 1**. Your `RULE_1` makes it list the areas a topic spans first, and only then split the work. That's why the same team handles healthcare, market research or creative industries without a code change.

**Try a failure too (Task 5.3).** Change one letter of your Firecrawl key in `.env` and run a topic. Every search comes back `ERROR`; the search agents say so under **Gaps** instead of inventing results, and the report tells you what's missing. Put the key back. Take a screenshot of a good run's final lines: that's your evidence for this lab.

## Run it

From your project folder, in your terminal:

| What | Command |
|---|---|
| Research any topic | `uv run coordinator.py "AI impact on the healthcare industry"` |
| Let the team ask for the topic | `uv run coordinator.py` |
| Check the Firecrawl tool on its own | `uv run tools.py` |
| One search agent on its own | `uv run agents.py search "Research how AI is changing medical imaging."` |
| The last report | open `report.md` |

Our runs are in `sample-output.txt`.

## Stretch · The same team in the Claude Agent SDK

```text
Make sdk_team.py: the same research team built with the Claude Agent SDK (uv add claude-agent-sdk), model
claude-haiku-5-5. Define "search" and "writer" as AgentDefinition subagents with the same system prompts. Connect
Firecrawl's remote MCP server (https://mcp.firecrawl.dev/v2/mcp, header Authorization: Bearer <FIRECRAWL_API_KEY from
.env>) and give the search agent only its firecrawl_search tool; expose save_report through an in-process SDK MCP
server and give it only to the writer; let the coordinator spawn the subagents with the Task tool, using RULE_1.
sdk_team.py takes the topic as its first argument.
```

**Run it in your terminal**, in your project folder:

```bash
uv run sdk_team.py "AI impact on the healthcare industry"
```

Compare the two. The SDK runs the loops and the Task tool for you, but the rules don't change: a subagent knows only what its prompt says, and the coordinator's system prompt owns the plan.

## On the exam

- **Blame the plan, not the workers (1.2).** When every subagent succeeds and the report still misses whole areas, the coordinator's decomposition is too narrow. Reject answers that fix the search or writer agent (simulator Lab 2).
- **Hub and spoke (1.2).** The coordinator routes everything: subagents never talk to each other, so every hand-off is visible and every error comes back to one place.
- **Subagents start empty (1.3).** A subagent does not inherit the coordinator's conversation. Paste in what it needs, with sources: your writer gets every finding and URL in its task.
- **Report the gap, don't hide it (5.3).** A failed or empty search comes back as a gap with its reason, and the report lists it. An empty result marked as success is the wrong answer (simulator Lab 27).

## Explain it back (with your trainer)

- **1.** In Step 6 every subagent succeeded. Which agent caused the missing sectors, and which line fixes it? Why not the search or writer agent's prompt? (Lab 2.)
- **2.** The writer never saw the searches. How did the findings reach it? What happens if the coordinator's writer task says only "write the report"?
- **3.** The search agent's tool came from Firecrawl's server with `list_tools`. What changes in your code if Firecrawl improves the tool's description next month? (Task 2.4.)
- **4.** Why does the search agent not get `save_report`, and the writer not get `firecrawl_search`? (Task 1.3.)
- **5.** With a broken key every search failed. What did the search agents return, and why is a gap better than an empty success? (Lab 27.)

## Troubleshooting

| You see | Fix prompt |
|---|---|
| `FIRECRAWL_API_KEY is missing` | Open `.env` yourself: `FIRECRAWL_API_KEY=fc-...` on its own line, no quotes, no spaces. Don't paste the key into the chat. |
| `401` or `Unauthorized` from Firecrawl, or every search `ERROR` | The key is wrong or was deleted. Copy it again from [firecrawl.dev/app/api-keys](https://www.firecrawl.dev/app/api-keys) into `.env`. |
| `402`, `429` or "insufficient credits" | The free plan's credits for this month are used up, or you hit its rate limit. Wait a minute and run again; check your credits on the Firecrawl dashboard. |
| `No module named 'mcp.client.streamable_http'` or an import error from `mcp` | "Use the MCP Python SDK v2 (mcp>=2.3,<3): streamable_http_client and create_mcp_http_client from mcp.client.streamable_http. Check AGENTS.md." |
| Your coding tool starts a research run itself and it takes minutes | Stop it. "Don't run coordinator.py or run_research: AGENTS.md says I run them. Only check that it imports." |
| The delegations run one after another (turn time = the sum) | "Run every delegate call from one coordinator turn at the same time with a ThreadPoolExecutor." |
| The coordinator searches one area per turn | "Rule 2 says send all the search tasks in ONE turn. Keep the system prompt exactly as given." |
| The writer shows `[]` and no `report.md`, or `(stopped: max_tokens)` | "The writer must save with save_report, and the subagents need max_tokens 16000: Claude thinks before it writes." |
| The report has claims with no URL | "Rule 4: the writer task must paste every finding with its URL. The writer uses ONLY the findings in its task." |
| `AttributeError: 'ThinkingBlock' object has no attribute 'text'` | "Read the reply by joining the text blocks of response.content, not content[0].text (AGENTS.md)." |
| `429` "concurrent requests ... exceeded" | Your Anthropic organisation's limit on requests at once. Wait a minute and run again; the coordinator gets the failed delegations back as errors and lists them as gaps. |
| `tool_use ids were found without tool_result blocks` | "Send every delegate tool_result in one user message right after the coordinator turn." |
