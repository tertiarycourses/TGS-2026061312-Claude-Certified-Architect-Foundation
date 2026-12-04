# Lab 36: CLAUDE.md and path rules for unit tests

> Topic 3 · coding lab · after Task 3.3 · Scenario 1: Customer Support Resolution Agent · Task statements 3.1, 3.3 · Vibe-coding lab · Claude Code · 30 minutes

**Write your team's testing rules once, in a file that loads only when Claude Code touches a test. Then ask for unit tests without mentioning a single rule, and watch every test follow them: the names, the error checks, even the first line of the file.**

**Why this lab:** Task 3.3 in your own project. A `.claude/rules/` file with a `paths:` glob loads only when Claude Code works on a matching file, and every test it writes follows it.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-36.html), or from `prompts.html` in this folder.

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| [31](../lab-31-build-the-customer-resolution-agent/) | Build the customer resolution agent | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| [32](../lab-32-build-a-multi-agent-research-team/) | Build a multi-agent research team | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| [33](../lab-33-pretooluse-hook-blocks-the-780-refund/) | A PreToolUse hook blocks the $780 refund | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| [34](../lab-34-posttooluse-hook-cleans-the-data/) | A PostToolUse hook cleans the data | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| [35](../lab-35-move-the-tools-to-an-mcp-server/) | Move the tools to an MCP server | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| **36 (this lab)** | **CLAUDE.md and path rules for unit tests** | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| [37](../lab-37-extract-100-invoices-into-a-rag-store/) | Turn 100 invoice PDFs into a store your agent can search | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| [38](../lab-38-a-human-approves-the-big-refunds/) | A human approves the big refunds | End of Topic 5, before the quiz | `orderly-agent` | 5.2, 1.4, 5.5 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## Three places Claude Code reads instructions from

| File | Who it is for | When it loads |
|---|---|---|
| `~/.claude/CLAUDE.md` | only you, on every project | every session |
| `./CLAUDE.md` (here it imports `@AGENTS.md`) | your team: it lives in git | every session in this project |
| `.claude/rules/testing.md` with `paths: tests/**/*.py` | your team, for one kind of file | only when Claude reads or edits a file that matches the path |

A rule that applies to tests only belongs in the third place. It costs no context while Claude works on `agent.py`, and it can't be forgotten when Claude works on a test. That's Tasks 3.1 and 3.3 in one folder.

## What you'll build

```
  orderly-agent/
    CLAUDE.md                     @AGENTS.md + what the project is and how to test it    (always loaded)
    AGENTS.md                     the rules every coding tool reads                       (always loaded)
    .claude/rules/testing.md      paths: tests/**/*.py -> the unit-test conventions       (loads on tests/ only)
    tests/test_tools.py           written by Claude Code, following testing.md
    pyproject.toml                pytest as a dev dependency, testpaths = ["tests"]
```

## What's in this folder

| File | What it is |
|---|---|
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | our run: the instruction files Claude Code listed before and after it touched `tests/`, and `pytest` |

## Before you start

- **This lab needs Claude Code**, because path-scoped rules in `.claude/rules/` are a Claude Code feature. Other tools have their own version: Cursor reads `.cursor/rules/*.mdc` with `globs:`, and Codex merges the `AGENTS.md` files from the repository root down to the folder you start it in (a `tests/AGENTS.md` applies when you work from `tests/`). The idea is the same; the file names and the trigger differ.
- Open your `orderly-agent` project folder from Lab 35 in Claude Code: `uv run test_agent.py` must say 9/9. Stuck? Ask your trainer.

**Tested on 5 Dec 2026** in Claude Code 2.1.335, two runs, at the end of the Lab 31-35 series. Both times Prompt 2 listed `CLAUDE.md` and `AGENTS.md` (and the user's own `~/.claude/CLAUDE.md`) but not `testing.md`; both test files followed every rule in `testing.md` (76 and 40 tests, all passing, no API calls); and both times Prompt 4 listed `testing.md` as new, loaded after Claude worked on files under `tests/`. Not a benchmark.

## Step 1 · Write the project memory and the path rule (7 minutes)

### Prompt 1

```text
Set up project memory and a path-scoped testing rule for this project. Don't write any tests yet.

1. Keep CLAUDE.md's first line @AGENTS.md. Under it add a short section "# Orderly support agent (Claude Code project memory)":
   tools.py holds the four support tools; support_server.py serves them over MCP; agent.py is the agentic loop with
   the PreToolUse and PostToolUse hooks in hooks.py. Run the unit tests with `uv run pytest -q`; run the live agent
   tests with `uv run test_agent.py`.
2. Create .claude/rules/testing.md with this exact content:
---
paths:
  - "tests/**/*.py"
---
# Unit-test rules (they load only when you work on files under tests/)

- Use pytest. Shared fixtures go in tests/conftest.py.
- Unit tests never call the Anthropic API, never start the MCP server and never read .env.
- Test the functions in tools.py directly: `from tools import ...`.
- Name every test test_<function>_<behaviour>, for example test_lookup_order_wrong_customer.
- Every failure case uses pytest.raises(ToolFailure) and asserts the errorCategory.
- Start every test file with this docstring: """Unit tests. Conventions: .claude/rules/testing.md"""
3. Run `uv add --dev pytest`.
4. In pyproject.toml add [tool.pytest.ini_options] with pythonpath = ["."] and testpaths = ["tests"]
   (so pytest never collects test_agent.py, which makes live API calls).
```

**Checkpoint.** `CLAUDE.md`, `.claude/rules/testing.md` and the `[tool.pytest.ini_options]` block exist. Read `testing.md` yourself: those six lines are the only place the conventions are written.

Now type **`/clear`** in Claude Code. It starts a fresh conversation in the same folder, so Claude forgets that it just wrote the rule. Only the files can tell it.

## Step 2 · Ask what Claude Code can see (3 minutes)

### Prompt 2

```text
Which instruction files (CLAUDE.md, AGENTS.md, rules) are loaded in your context right now? List each path.
Don't open or search any file to answer: tell me only what is already loaded.
```

**Checkpoint.** Claude names `CLAUDE.md` and `AGENTS.md` (plus your own `~/.claude/CLAUDE.md` if you have one). It does **not** name `.claude/rules/testing.md`: nothing under `tests/` has been touched yet, so the rule hasn't loaded.

## Step 3 · Ask for tests, without the rules (12 minutes)

### Prompt 3

```text
Write unit tests for tools.py in tests/test_tools.py.
```

That's the whole prompt. Don't add any conventions. **Run it in your terminal**, in your project folder:

```bash
uv run pytest -q
```

**Checkpoint.** All tests pass (ours: `31 passed`, in a hundredth of a second, because no test calls the API). Open `tests/test_tools.py` and tick off the rules you never typed:

- the first line is `"""Unit tests. Conventions: .claude/rules/testing.md"""`;
- every test is named `test_<function>_<behaviour>`, such as `test_lookup_order_wrong_customer`;
- every failure case uses `pytest.raises(ToolFailure)` and checks the `errorCategory`;
- nothing imports `anthropic`, starts `support_server.py` or reads `.env`.

If a test fails, paste this into Claude Code:

```text
uv run pytest -q has a failing test. Show me which one and why. If tools.py is right, fix the test, following .claude/rules/testing.md.
```

## Step 4 · Ask again (3 minutes)

### Prompt 4

```text
Read tests/test_tools.py. Then list the instruction files loaded in your context again. Which one is new, and why did it load now?
```

**Checkpoint.** This time Claude lists `.claude/rules/testing.md` too, and says it loaded because a file matching `tests/**/*.py` was read or written. A rule with `paths:` waits for a matching file; `CLAUDE.md` is always there. In our runs the rule arrived right after Claude's first write to `tests/`, and in one run Claude then rewrote its first draft to match it: the rule shapes the file even when it loads mid-task.

## Run it

From your project folder. Run them yourself in a terminal, or with `!` in Claude Code.

| What | Command |
|---|---|
| The unit tests: fast, free, no API calls | `uv run pytest -q` |
| The live agent tests from Lab 34: nine checks, real API calls | `uv run test_agent.py` |
| See which memory files Claude Code loaded | `/memory` in Claude Code |

## On the exam

- **Path-scoped rules (3.3).** A `.claude/rules/` file with a `paths:` glob in its YAML frontmatter loads only when Claude Code works on a matching file, so the test rules cost no context while you edit `agent.py`.
- **Globs beat folder CLAUDE.md files (3.3).** When the convention follows a file type spread across the tree, such as `**/*.test.tsx`, choose one glob rule over a CLAUDE.md in every folder (simulator Lab 15).
- **Where each instruction lives (3.1).** `~/.claude/CLAUDE.md` is yours alone; the project's `CLAUDE.md` is shared through git. A rule a teammate never sees is usually in the wrong file.

## Explain it back (with your trainer)

- **1.** You put a rule in `~/.claude/CLAUDE.md`. Does your teammate get it when they clone the repo? Where should a team rule go instead?
- **2.** Why does the testing rule live in `.claude/rules/` with `paths:`, and not in `CLAUDE.md`?
- **3.** Before Step 4, Claude did not have `testing.md` loaded, yet the tests followed it. When did it load?
- **4.** Why does `testpaths = ["tests"]` matter in this project?

## Troubleshooting

| You see | Fix prompt |
|---|---|
| `pytest` runs `test_agent.py` and makes live calls | "Set testpaths = ["tests"] under [tool.pytest.ini_options] in pyproject.toml." |
| `ModuleNotFoundError: No module named 'tools'` | "Set pythonpath = ["."] under [tool.pytest.ini_options] in pyproject.toml." |
| The tests ignore the conventions | Check the frontmatter yourself: `paths:` must be the first thing in the file, between two `---` lines, with the glob in quotes. Then `/clear` and ask again. |
| Claude lists testing.md in Step 2 | It opened or searched files to answer. Run `/clear` and ask again with "don't open or search any file". |
| You use Cursor or Codex | Put the same six lines in `.cursor/rules/testing.mdc` with `globs: tests/**/*.py`, or in `tests/AGENTS.md` for Codex (start Codex in `tests/`). |
