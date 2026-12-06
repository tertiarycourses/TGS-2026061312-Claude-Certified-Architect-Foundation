# Claude Certified Architect Foundation

Prepare for Anthropic's CCAR-F exam task statement by task statement: answer each of the 30 as an exam-style question, then watch Claude run the scenario live.

| Course detail | Information |
|---|---|
| Course code | `TGS-2026061312` |
| Programme | WSQ |
| Duration | 2 days / 16 hours (14 hours of training, 2 hours of assessment) |
| Courseware release | Trainer slides v4.6, Lesson Plan v4.4, Learner Guide v4.4 (7 Dec 2026) |
| Official exam guide | [Anthropic's CCAR-F Exam Guide v1.0 (PDF, 39 pages)](exam-guide/Claude-Certified-Architect-Foundations-Exam-Guide-v1.0.pdf) |
| Exam-question labs | [Run all 30 labs live in your browser](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) |
| Practice exam | [60 questions, scored by domain](https://exams.tertiaryinfotech.com/practice-exams/anthropic/anthropic-cca-foundations) |
| Registration | [View course details and register](https://www.tertiarycourses.com.sg/wsq-claude-certified-architect-foundation.html) |
| Funding | Up to 70% course fee funding for eligible learners and employers. Eligibility and current terms apply. |

![The lab site: five domains, 30 task statements, 30 live labs](screenshot.png)

## About the course

A two-day WSQ course that prepares you for Anthropic's Claude Certified Architect - Foundations (CCAR-F) exam. Day 1 covers Topics 1 to 3, Day 2 Topics 4 and 5, the practice exam and the WSQ assessment. Each of the exam's 30 task statements has a **simulator lab**: an exam-style question, then a live run in your browser that shows the trap and the fix. Inside the topics, eight **coding labs** build what the questions describe with an AI coding tool: a customer resolution agent with hooks and an MCP server, a multi-agent research team with live web search, project rules for Claude Code, an invoice RAG store and a human review step. Each topic ends with a 5-question quiz on the LMS.

## The exam at a glance

| | |
|---|---|
| Exam code | CCAR-F |
| Questions and time | 60 questions in 120 minutes |
| Format | Multiple-choice and multiple-response questions; each question states how many answers to select |
| Delivery and fee | Proctored, online or at a test centre; $125 USD per attempt |
| Scenarios | Four of the six official scenarios, drawn at random, so prepare all six |
| Domains | Five, weighted 27%, 18%, 20%, 20% and 15% |
| Pass mark | 720 on a scale of 100 to 1,000, against a fixed standard; the score report also shows percent-correct by domain |
| Retakes | Wait 14 days after a first fail, 30 after a second and 90 after a third; at most four attempts in a rolling 12 months, each at the full fee |
| Validity | 12 months; renewing on time is free, through a non-proctored assessment |

These figures are from Anthropic's **[Exam Guide v1.0](exam-guide/Claude-Certified-Architect-Foundations-Exam-Guide-v1.0.pdf)** (effective July 2026), which is in this repository. Read it first: it lists the six scenarios, all 30 task statements with the knowledge and skills behind each, 12 sample questions with explanations, four preparation exercises, and the in-scope and out-of-scope topics. The guide can change without notice, so check Anthropic's current version before you book.

The exam tests judgement more than recall. Most questions describe a system that is failing and offer several fixes that all sound reasonable; the distractors are usually a stronger prompt where the rule belongs in code, or a stricter schema where the meaning needs checking. Many questions sit on the seams between domains. Domain 5 carries only 15% of the score but appears in Scenarios 1, 2, 3 and 6, so at least two of your four scenarios will lean on it.

## How the course prepares you

1. **All 30 task statements, as exam questions.** Each simulator lab on the [lab site](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) opens with a four-option question in the exam's style. You commit to an answer, then press **Simulate it live** and watch the scenario run on `claude-haiku-5-5`: the lab's scenario board lights up row by row (the trap first, then the fix), beside a live diagram of the pattern (the agentic loop, the hook gates, a coordinator and its subagents, or separate passes and session forks), the code running, the API request and the outcome. The run pauses after the trap until you press **Proceed**. Nothing to install.
2. **Build what the questions describe, inside each topic.** Right after the task it builds, each coding lab (31 to 38) gives you copy-ready prompts for your AI coding tool. Labs 31 and 33 to 38 grow one customer resolution agent in one folder: one call and a chatbot, then the agentic loop (31), a PreToolUse hook (33), a PostToolUse hook and live tests (34), an MCP server with `tool_choice` (35), and CLAUDE.md with a path rule for its unit tests (36). Lab 32 builds a multi-agent research team in four steps (the project, the tools with Firecrawl's MCP search tool, the subagents, the coordinator), researches any topic on the live web, then swaps in the exam scenario's narrow plan to show why the coordinator's rule 1 matters. Lab 37 extracts 100 invoices into a RAG store; in Lab 38 a refund over $500 emails you the case through Resend, and only your Approve click lets it through the hook. The loop, the MCP server and the hooks become things you have run, not terms you have memorised.
3. **The big picture, the practice exam, then the WSQ assessment.** After Topic 5, Anthropic's [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) ties it together: six stages run as a loop, and every stage uses something you built in this course. Then you sit the [practice exam](https://exams.tertiaryinfotech.com/practice-exams/anthropic/anthropic-cca-foundations) in Practice mode and review your score by domain. After it come the exam's format and fee, what it won't ask, the rules for retakes, and how to register. The course closes with the WSQ assessment: a Written Assessment and a Case Study built on the simulator labs.

![Lab 5 after a live run: with the $500 rule deleted from the prompt, Phase 1 pays the $780 refund; in Phase 2 the PreToolUse hook denies it and Claude escalates to a human](screenshot-lab.png)

*Lab 5 after a live run. Someone deleted the $500 refund rule from the prompt: in Phase 1 the agent pays Arjun $780; in Phase 2 a PreToolUse hook denies the same call and Claude escalates to a human instead.*

## Learning outcomes

By the end of the course you will be able to:

- Design bounded agentic loops and multi-agent orchestration with explicit handoffs, state and stop conditions.
- Engineer reliable tool and MCP integrations with precise schemas, structured errors and least-privilege tool distribution.
- Configure Claude Code projects with scoped instructions, reusable skills, rules, plan mode and CI/CD workflows.
- Produce validated structured outputs using clear criteria, few-shot examples, batching and review loops.
- Manage context, uncertainty, provenance and human escalation in large, long-running AI systems.

## Topics covered

One topic per exam domain: Topics 1 to 3 on Day 1, Topics 4 and 5 on Day 2. The coding labs sit inside their topics.

| Topic | Exam domain | Exam weight | Task statements | Simulator labs | Coding labs |
|---|---|---:|---|---|---|
| Topic 1 | Agentic Architecture & Orchestration | 27% | 1.1–1.7 | 1–7 | 31, 32, 33, 34 |
| Topic 2 | Tool Design & MCP Integration | 18% | 2.1–2.5 | 8–12 | 35 |
| Topic 3 | Claude Code Configuration & Workflows | 20% | 3.1–3.6 | 13–18 | 36 |
| Topic 4 | Prompt Engineering & Structured Output | 20% | 4.1–4.6 | 19–24 | 37 |
| Topic 5 | Context Management & Reliability | 15% | 5.1–5.6 | 25–30 | 38 |

## The six exam scenarios

Each simulator is one official exam scenario. In the simulator labs you run all six in the browser on the [lab site](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/). The folders below hold the same scenarios as optional local Python versions on the [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), run with [uv](https://docs.astral.sh/uv/). The customers and data are fake. Claude is real.

1. **[Customer Support Resolution Agent](labs/simulators/simulator-1-customer-support/)**: Your agent has refund powers. Prove it knows when not to use them.
2. **[Code Generation with Claude Code](labs/simulators/simulator-2-code-generation/)**: Claude Code, configured so the whole team gets the same teammate.
3. **[Multi-Agent Research System](labs/simulators/simulator-3-multi-agent-research/)**: One coordinator, four specialists, zero invented citations.
4. **[Developer Productivity with Claude](labs/simulators/simulator-4-developer-productivity/)**: Find your way around a legacy repo without drowning in it.
5. **[Claude Code for Continuous Integration](labs/simulators/simulator-5-ci-cd/)**: A reviewer in the pipeline that developers don't learn to ignore.
6. **[Structured Data Extraction](labs/simulators/simulator-6-structured-extraction/)**: Messy documents in, trustworthy records out.

### Simulator labs: nothing to install

Open the **[lab site](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/)**, paste your Anthropic API key (it starts with `sk-ant-`) into the sidebar (the eye icon shows or hides it), press **Save**, then **Test**. The key stays in your browser and is sent only to Anthropic. Every lab calls `claude-haiku-5-5`, so a whole lab usually costs under one US cent.

### Coding labs: vibe-code on your laptop

Prompts write the code; you run it. You need an AI coding tool that can edit files and run commands (Claude Code, Codex, Antigravity, Cursor or similar) and an Anthropic API key. Lab 32 also needs a free [Firecrawl API key](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/firecrawl-key.html); Lab 36 needs Claude Code.

1. Open your coding tool in a new, empty folder called `orderly-agent`.
2. Open [Lab 31's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-31.html) and paste the prompts one at a time. Under each prompt, a dark **Terminal** card holds the command that runs the code: copy it into a terminal in your project folder (in your editor, **Terminal → New Terminal**; in Claude Code you can also type `!` and the command). Prompt 1 installs uv if you don't have it, downloads the lab's data and creates `.env` with a placeholder.
3. Open `.env` in your editor and replace `paste-your-key-here` with your key. Type it there yourself, never into the chat. Labs 33, 34, 35 and 36 carry on in the same folder.
4. For Lab 32, open the coding tool in a second empty folder, `research-team`, and follow [Lab 32's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-32.html) the same way.

To run the simulator labs' scenarios locally instead, double-click `labs/start-labs.command` (Mac) or `labs\start-labs.cmd` (Windows); see [labs/START-LABS.md](labs/START-LABS.md).

## Labs

Every lab has its own folder with a step-by-step `README.md` and `README.pdf`.

### Simulator labs (1–30) and coding labs (31–38), by topic

Each topic table lists its simulator labs; the coding labs that sit inside the topic follow it, in teaching order.

**Topic 1: Agentic Architecture & Orchestration (27% of the exam)**

| Lab | Task statement | Scenario | What the question turns on |
|---|---|---|---|
| 1 | 1.1 | 1 | [Watch one refund go round the loop](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=1) ([guide](labs/lab-01-watch-one-refund-go-round-the-loop/)) |
| 2 | 1.2 | 3 | [Every subagent succeeds, and the report still misses half the topic](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=2) ([guide](labs/lab-02-every-subagent-succeeds-and-the-report/)) |
| 3 | 1.3 | 2 | [A /parallel-review that can't fan out because Task isn't allowed](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=3) ([guide](labs/lab-03-a-parallel-review-that-can-t-fan-out/)) |
| 4 | 1.4 | 1 | [12% of cases skip get_customer: fix it with a gate, not a sentence](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=4) ([guide](labs/lab-04-12-of-cases-skip-get-customer-fix-it/)) |
| 5 | 1.5 | 1 | [The prompt forgot the $500 rule. The hook did not.](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=5) ([guide](labs/lab-05-the-prompt-forgot-the-500-rule-the-hook/)) |
| 6 | 1.6 | 6 | [60-page packets: section passes first, reconcile second](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=6) ([guide](labs/lab-06-60-page-packets-section-passes-first/)) |
| 7 | 1.7 | 2 | [Two attempts, one analysis: fork the session, checkpoint the files](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=7) ([guide](labs/lab-07-two-attempts-one-analysis-fork-the/)) |

**Coding labs in this topic**

| Lab | When | Task statements | What you build |
|---|---|---|---|
| 31 | after Task 1.1 | 1.1, 2.1 | [Build the customer resolution agent: one call, a chatbot, then the agentic loop and four tools](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-31.html) ([folder](labs/lab-31-build-the-customer-resolution-agent/)) |
| 32 | after Task 1.2 | 1.2, 1.3, 2.4, 5.3 | [Build a multi-agent research team in four steps: tools (Firecrawl's MCP search), subagents, coordinator; any topic, live web search](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-32.html) ([folder](labs/lab-32-build-a-multi-agent-research-team/)) |
| 33 | after Task 1.5 | 1.5, 1.4 | [A PreToolUse hook blocks the $780 refund](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-33.html) ([folder](labs/lab-33-pretooluse-hook-blocks-the-780-refund/)) |
| 34 | after Task 1.5 | 1.5 | [A PostToolUse hook cleans the data, then nine live checks](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-34.html) ([folder](labs/lab-34-posttooluse-hook-cleans-the-data/)) |

**Topic 2: Tool Design & MCP Integration (18% of the exam)**

| Lab | Task statement | Scenario | What the question turns on |
|---|---|---|---|
| 8 | 2.1 | 6 | [One analyze_document tool does three jobs badly](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=8) ([guide](labs/lab-08-one-analyze-document-tool-does-three/)) |
| 9 | 2.2 | 1 | [The refund failed. The customer was told it worked.](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=9) ([guide](labs/lab-09-the-refund-failed-the-customer-was-told/)) |
| 10 | 2.3 | 5 | [Review and test generation fight over one Claude call](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=10) ([guide](labs/lab-10-review-and-test-generation-fight-over/)) |
| 11 | 2.4 | 2 | [Commit the server, never the token](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=11) ([guide](labs/lab-11-commit-the-server-never-the-token/)) |
| 12 | 2.5 | 4 | [/find-callers needs Grep with a glob, not Bash](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=12) ([guide](labs/lab-12-find-callers-needs-grep-with-a-glob-not/)) |

**Coding labs in this topic**

| Lab | When | Task statements | What you build |
|---|---|---|---|
| 35 | after Task 2.4 | 2.4, 2.2, 2.3 | [Move the tools to an MCP server, keep the hooks, then try `tool_choice`](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-35.html) ([folder](labs/lab-35-move-the-tools-to-an-mcp-server/)) |

**Topic 3: Claude Code Configuration & Workflows (20% of the exam)**

| Lab | Task statement | Scenario | What the question turns on |
|---|---|---|---|
| 13 | 3.1 | 2 | [Which instructions actually reached Claude?](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=13) ([guide](labs/lab-13-which-instructions-actually-reached/)) |
| 14 | 3.2 | 1 | [Keep a noisy case review out of your main session](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=14) ([guide](labs/lab-14-keep-a-noisy-case-review-out-of-your/)) |
| 15 | 3.3 | 3 | [Testing rules for test files spread across every folder](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=15) ([guide](labs/lab-15-testing-rules-for-test-files-spread/)) |
| 16 | 3.4 | 2 | [Replacing the auth layer: nobody agrees on the boundary, so plan](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=16) ([guide](labs/lab-16-replacing-the-auth-layer-nobody-agrees/)) |
| 17 | 3.5 | 3 | [Two linked defects go in one detailed request](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=17) ([guide](labs/lab-17-two-linked-defects-go-in-one-detailed/)) |
| 18 | 3.6 | 5 | [The nightly job hangs because nobody can press Enter](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=18) ([guide](labs/lab-18-the-nightly-job-hangs-because-nobody-can/)) |

**Coding labs in this topic**

| Lab | When | Task statements | What you build |
|---|---|---|---|
| 36 | after Task 3.3 | 3.1, 3.3 | [CLAUDE.md and path rules for unit tests (Claude Code)](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-36.html) ([folder](labs/lab-36-claude-md-and-path-rules-for-unit-tests/)) |

**Topic 4: Prompt Engineering & Structured Output (20% of the exam)**

| Lab | Task statement | Scenario | What the question turns on |
|---|---|---|---|
| 19 | 4.1 | 5 | ["Only high confidence" didn't quiet the reviewer](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=19) ([guide](labs/lab-19-only-high-confidence-didn-t-quiet-the/)) |
| 20 | 4.2 | 2 | ["Clean this up" means three things: show which one you mean](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=20) ([guide](labs/lab-20-clean-this-up-means-three-things-show/)) |
| 21 | 4.3 | 6 | [Know your tool_choice options, and check what came back](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=21) ([guide](labs/lab-21-know-your-tool-choice-options-and-check/)) |
| 22 | 4.4 | 6 | [Retry when the format is wrong, stop when the data is absent](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=22) ([guide](labs/lab-22-retry-when-the-format-is-wrong-stop-when/)) |
| 23 | 4.5 | 1 | [Prove the template before 35,000 transcripts](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=23) ([guide](labs/lab-23-prove-the-template-before-35-000/)) |
| 24 | 4.6 | 5 | [14 files, shallow comments: split the review](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=24) ([guide](labs/lab-24-14-files-shallow-comments-split-the/)) |

**Coding labs in this topic**

| Lab | When | Task statements | What you build |
|---|---|---|---|
| 37 | end of Topic 4 | 4.3, 4.4 | [Extract 100 invoices into a RAG store, then make it the order lookup](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-37.html) ([folder](labs/lab-37-extract-100-invoices-into-a-rag-store/)) |

**Topic 5: Context Management & Reliability (15% of the exam)**

| Lab | Task statement | Scenario | What the question turns on |
|---|---|---|---|
| 25 | 5.1 | 1 | [Refund amount jumped to the wrong order](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=25) ([guide](labs/lab-25-refund-amount-jumped-to-the-wrong-order/)) |
| 26 | 5.2 | 1 | [55% first-contact resolution: calibrate with criteria and examples](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=26) ([guide](labs/lab-26-55-first-contact-resolution-calibrate/)) |
| 27 | 5.3 | 3 | [The search timed out: tell the coordinator everything](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=27) ([guide](labs/lab-27-the-search-timed-out-tell-the/)) |
| 28 | 5.4 | 4 | [Delegate the noisy search, keep a scratchpad](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=28) ([guide](labs/lab-28-delegate-the-noisy-search-keep-a/)) |
| 29 | 5.5 | 6 | [The aggregate masks a segment: break it and watch](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=29) ([guide](labs/lab-29-the-aggregate-masks-a-segment-break-it/)) |
| 30 | 5.6 | 3 | [A vendor benchmark isn't a peer-reviewed study](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab.html?n=30) ([guide](labs/lab-30-a-vendor-benchmark-isn-t-a-peer-reviewed/)) |

**Coding labs in this topic**

| Lab | When | Task statements | What you build |
|---|---|---|---|
| 38 | end of Topic 5 | 1.4, 5.2 | [Two prompts: a refund over $500 emails you the case through Resend; your Approve click lets it through the hook](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-38.html) ([folder](labs/lab-38-a-human-approves-the-big-refunds/)) |

### Practice exam

Sit the [practice exam](https://exams.tertiaryinfotech.com/practice-exams/anthropic/anthropic-cca-foundations) in Practice mode after Topic 5, review your score by domain, and go back to the labs for your weakest domain. Sit it again under timed conditions (60 questions, 120 minutes) before you book the real exam.

## In this repository

- [Anthropic's CCAR-F Exam Guide v1.0, PDF](exam-guide/Claude-Certified-Architect-Foundations-Exam-Guide-v1.0.pdf)
- [Trainer slides, PowerPoint](courseware/TGS-2026061312-Claude-Certified-Architect-Foundation-Trainer-Slides-v4.6.pptx) and [PDF](courseware/TGS-2026061312-Claude-Certified-Architect-Foundation-Trainer-Slides-v4.6.pdf)
- [Lesson Plan, Word](courseware/LP-Claude-Certified-Architect-Foundation-v4.4.docx) and [PDF](courseware/LP-Claude-Certified-Architect-Foundation-v4.4.pdf)
- [Learner Guide, Word](courseware/LG-Claude-Certified-Architect-Foundation-v4.4.docx), [PDF](courseware/LG-Claude-Certified-Architect-Foundation-v4.4.pdf) and [Markdown](courseware/LG-Claude-Certified-Architect-Foundation-v4.4.md)
- [The labs folder](labs/): 30 simulator lab folders, the coding lab folders (31–38) and the six Python simulators
- [`docs/`](docs/): the source of the [lab site](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) (GitHub Pages)

Your API key stays on your machine: the lab site keeps it in your browser only, and the coding labs read it (and Lab 32's Firecrawl key) from a `.env` file that is never committed.

## What isn't here

Assessment papers, answer keys, the Facilitator Guide, the Assessment Plan, source references and credentials stay private. Trainers and learners get them through the LMS.

## Acknowledgements

The original lab scenarios were informed by publicly available study projects from [Paul Larionov](https://github.com/paullarionov/claude-certified-architect), [Ade Regil](https://github.com/aderegil/claude-certified-architect) and [Daron Yondem](https://github.com/daronyondem/claude-architect-exam-guide). No assessment or solution content from those repositories is redistributed here.

Lab questions come from the exam guide's task statements and official samples, and from SkillCertPro's Part 1 practice exam (third-party and unofficial). They are written for practice and are not real exam items.

## Provider

Provided by [Tertiary Infotech Academy Pte Ltd](https://www.tertiarycourses.com.sg/) (UEN 201200696W).

This is independent exam-preparation courseware. Claude and the Claude Certified Architect exam are Anthropic's.
