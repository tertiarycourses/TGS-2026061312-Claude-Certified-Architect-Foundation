# Lab 37: Turn 100 invoice PDFs into a store your agent can search

> Topic 4 · coding lab · end of Topic 4, before the quiz · Scenario 6: Structured Data Extraction, plugged into Scenario 1 · Task statements 4.3, 4.4 · Vibe-coding lab · Claude Haiku 5.5 · 40 minutes

**Orderly's order history lives in 100 PDF invoices. Some print the date as 01/10/2026, some as "November 27th, 2026". One has no email. One is a credit note, not an invoice. Upload all 100, let Claude pull six fields out of each one into a JSON schema your code checks, store them in Chroma, and ask questions in plain English. Then your support agent stops reading `backend.json` for orders and reads the invoices instead.**

**Why this lab:** Tasks 4.3 and 4.4 on 100 invoice PDFs. The schema guarantees the shape, validation catches the format, and neither catches meaning.

**Lab page:** [the main lab page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/) lists every lab. Copy the prompts from [this lab's prompt page](https://tertiarycourses.github.io/TGS-2026061312-Claude-Certified-Architect-Foundation/lab-37.html), or from `prompts.html` in this folder.

## The scenario

Scenario 6: *You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JSON schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.*

Simulator Labs 21 and 22 showed you the two rules on a handful of documents. Here you apply them to 100 at once, and the downstream system is your own support agent from Scenario 1.

| Exam task | What it looks like in this lab |
|---|---|
| 4.3 Structured output with tool use and JSON schemas | `tool_choice` forces the `extract_invoice` tool, so every reply is JSON in your schema. Fields the document may lack are nullable, so Claude has a legal way to say "not printed" instead of inventing a value. |
| 4.4 Validation, retry and feedback loops | Your code checks every extraction. A **format** error (date not ISO, id not `ORD-####`) is retried once with the exact error. **Absent** data is left null and flagged for a human: no retry can supply what the page doesn't show. |
| 4.5 Batch processing (mentioned, not built) | 100 invoices that nobody waits for are a job for the Message Batches API: half the price, results within 24 hours. You call the API directly here because the class is waiting. |

## The eight coding labs

| Lab | Title | When | Project folder | Exam tasks |
|---|---|---|---|---|
| [31](../lab-31-build-the-customer-resolution-agent/) | Build the customer resolution agent | Topic 1, after Task 1.1 | `orderly-agent` | 1.1, 2.1 |
| [32](../lab-32-build-a-multi-agent-research-team/) | Build a multi-agent research team | Topic 1, after Task 1.2 | `research-team` | 1.2, 1.3, 2.4, 5.3 |
| [33](../lab-33-pretooluse-hook-blocks-the-780-refund/) | A PreToolUse hook blocks the $780 refund | Topic 1, after Task 1.5 | `orderly-agent` | 1.5, 1.4 |
| [34](../lab-34-posttooluse-hook-cleans-the-data/) | A PostToolUse hook cleans the data | Topic 1, after Task 1.5 | `orderly-agent` | 1.5 |
| [35](../lab-35-move-the-tools-to-an-mcp-server/) | Move the tools to an MCP server | Topic 2, after Task 2.4 | `orderly-agent` | 2.4, 2.2, 2.3 |
| [36](../lab-36-claude-md-and-path-rules-for-unit-tests/) | CLAUDE.md and path rules for unit tests | Topic 3, after Task 3.3 | `orderly-agent` | 3.1, 3.3 |
| **37 (this lab)** | **Turn 100 invoice PDFs into a store your agent can search** | End of Topic 4, before the quiz | `orderly-agent` | 4.3, 4.4 |
| [38](../lab-38-a-human-approves-the-big-refunds/) | A human approves the big refunds | End of Topic 5, before the quiz | `orderly-agent` | 1.4, 5.2 |

Labs 31, 33, 34, 35, 36, 37 and 38 grow one support agent in **one project folder**, `orderly-agent`: each starts where the last one ended. Lab 32 builds a research team in a folder of its own, `research-team`. A 5-question topic quiz on the LMS ends each topic. If you get stuck, ask your trainer.

## What you'll build

```
  invoice-pdfs/ (100 PDFs) --upload--> app.py  http://localhost:8000
                                          |
                                          v
  ingest.py   one chunk per PDF (pypdf), 8 PDFs at a time
     |
     +-- extract.py   claude-haiku-5-5, tool_choice = extract_invoice (JSON schema, nullable fields)
     |                validate() in code -> format error? ONE retry with the error
     |                                   -> value absent?  null + flag, no retry
     v
  invoice_store/   Chroma, collection "invoices": id = file name, document = the PDF's text,
                   metadata = document_type, customer_name, customer_email, order_id, order_date, items, total, flags
     |
     +-- ask.py        "Which orders did Mei Lin place in November?" -> search + filter -> answer citing [inv-062.pdf]
     +-- tools.py      lookup_order now reads the store (the support agent from Labs 31-36)
```

## What's in this folder

| File | What it is |
|---|---|
| `starter/invoices-100.zip` | 100 fictional Orderly PDFs: 99 invoices and 1 credit note. Every name and email is invented. Prompt 1 downloads it. |
| `prompts.html` | every prompt below, each with a Copy button |
| `solution/` | our finished code, for your trainer only: it is not in the GitHub repo. Build your own with the prompts. |
| `sample-output.txt` | our run: the extractions, the ingest summary, `ask.py`, `test_invoices.py` 10/10, `pytest`, `test_agent.py` 9/9 and the agent answering from an invoice |

## Before you start

- Open your `orderly-agent` project folder from Lab 36 in your AI coding tool: `uv run test_agent.py` must say 9/9. Stuck? Ask your trainer for `solution/` from Lab 36.
- **The first run downloads Chroma's embedding model** (all-MiniLM-L6-v2, about 80 MB) into your home folder. On a slow connection, the first ingest takes a minute longer. After that it works offline.
- Cost: extracting all 100 invoices with Haiku 5.5 took about 122,000 input and 22,000 output tokens in our run, about US$0.02. Each question to `ask.py` costs a fraction of a cent.

**Tested on 5 Dec 2026.** We pasted these six prompts, verbatim and in one conversation, into Claude Code 2.1.335 (five runs) and Codex 0.172.0 (one run). Each run started from a copy of our Lab 36 `orderly-agent` folder, with `invoices-100.zip` already in it, because the download link goes live only when the lab is published. All 6 builds passed `test_invoices.py` 10/10, their unit tests and `test_agent.py` 9/9, plus 10 checks of our own. Measured against the answer key we made the PDFs from, the builds got 599 or 600 of the 600 fields right. Not a benchmark: your tool, model and wording will differ. Antigravity has no headless mode, so we couldn't machine-test it; the prompts use no tool-specific feature.

## Step 1 · Download the invoices (3 minutes)

### Prompt 1

```text
This folder is Orderly's support agent from Labs 31 to 36. Now we add an invoice store. Do each step, then tell me what you did.

1. If invoices-100.zip is not in this folder, download it into this folder from
   https://raw.githubusercontent.com/tertiarycourses/TGS-2026061312-Claude-Certified-Architect-Foundation/master/labs/lab-37-extract-100-invoices-into-a-rag-store/starter/invoices-100.zip
2. Unzip it here. It creates invoice-pdfs/ with 100 PDF files. Don't change them.
3. Run `uv add chromadb pypdf flask`.
4. Add invoices/, invoice_store/ and invoice-pdfs/ to .gitignore.
5. Add these rules to AGENTS.md, keeping the existing ones:
   - Invoices: one chunk per PDF (the whole text of every page, read with pypdf). The Chroma store is
     chromadb.PersistentClient("invoice_store"), collection "invoices", Chroma's default embedding function
     (don't pass one). Document id = the PDF's file name.
   - Chroma metadata values must be str, int, float or bool, never None or a list: store an absent value as ""
     and a list as a JSON string.
   - Extraction calls Claude with tool_choice {"type": "tool", "name": "extract_invoice"}. Haiku 5.5 rejects
     temperature, top_p and top_k: never send them.
   - Never invent a value a document does not show.

Then tell me how many PDFs are in invoice-pdfs/ (don't list them) and what you added to AGENTS.md.
```

**Checkpoint.** `invoice-pdfs/` holds 100 files, `inv-001.pdf` to `inv-100.pdf`. Open two or three in your PDF viewer: the layouts differ on purpose.

## Step 2 · Extract one invoice into a JSON schema (10 minutes)

### Prompt 2

```text
Create extract.py. Follow AGENTS.md.

1. pdf_text(path): the text of every page of a PDF, joined (one chunk per PDF).
2. EXTRACT_TOOL: an Anthropic tool named extract_invoice. Its input_schema has six required fields:
   - document_type: "invoice", "credit_note" or "other"
   - customer_name: string or null
   - customer_email: string or null. The customer's own email, never Orderly's accounts@orderly.example.com;
     null when the document prints none.
   - order_id: string or null, format ORD-#### ("ORD 5544" or "ORD5544" is ORD-5544)
   - order_date: string or null, ISO YYYY-MM-DD. Slash and dot dates on Orderly documents are day first:
     01/10/2026 is 2026-10-01.
   - items: a list of {item, price}, every line item on every page; price is a plain number ("S$1,250.00" is 1250.0)
3. validate(data) returns a list of format errors: an email that is not shaped like an email (or is Orderly's own),
   an order_id that is not ORD-####, an order_date that is not ISO YYYY-MM-DD, a price that is not a number above 0,
   a document_type outside the three. A null is NOT an error.
4. extract_invoice(text) calls claude-haiku-5-5 (max_tokens 4096) with the document and the forced tool.
   If validate finds errors, retry ONCE: send back the assistant turn and a tool_result with is_error true that
   lists the exact errors and says to use null when the document does not show a value. Never retry for a null.
   Return the six fields plus flags (a list: missing_<field> for each null field, not_an_invoice:<type> for
   anything but an invoice, invalid:<error> if the retry still failed), retries (0 or 1) and usage (input and
   output tokens).
5. `uv run extract.py <pdf>` prints the result as JSON.
```

**Run it in your terminal**, in your project folder:

```bash
uv run extract.py invoice-pdfs/inv-066.pdf
```

```bash
uv run extract.py invoice-pdfs/inv-041.pdf
```

```bash
uv run extract.py invoice-pdfs/inv-007.pdf
```

**Checkpoint.** `inv-066.pdf` prints the date `01/10/2026`; you get `"order_id": "ORD-5501"` and `"order_date": "2026-10-01"`: Mei Lin's $120 lamp from Lab 31. `inv-041.pdf` is a credit note: `"document_type": "credit_note"`, flagged `not_an_invoice:credit_note`. Ours also showed `"retries": 1`: Claude first wrote the credited price as a negative number, `validate()` said "must be a number above 0", and the retry fixed it. `inv-007.pdf` prints no customer email: you get `"customer_email": null` and the flag `missing_customer_email`, with no retry. Claude didn't copy Orderly's own address from the footer.

## Step 3 · Ingest the PDFs into Chroma (7 minutes)

### Prompt 3

```text
Create store.py and ingest.py. Follow AGENTS.md.

- store.py: collection() returns the Chroma collection "invoices" in invoice_store/ (PersistentClient with
  anonymized telemetry off, Chroma's default embedding function). Open the client once and reuse it
  (functools.lru_cache): a web page and a background ingest will share it.
- ingest.py: ingest_folder(folder, progress=None, limit=None) extracts every PDF in the folder (sorted by name,
  only the first `limit` if given) that is not in the store yet, 8 at a time in parallel with a ThreadPoolExecutor,
  using extract_invoice from extract.py. Write to Chroma from the main thread only, with upsert:
  id = file name, document = the PDF's whole text, metadata = document_type, customer_name, customer_email,
  order_id, order_date, order_month (YYYY-MM), items_json, total (the sum of the prices), flags (comma-separated)
  and retries. Absent values become "" (AGENTS.md).
- Print one line per PDF (file, type, order_id, date, customer, number of items, total, retries, flags), call
  progress(done, total) when given, and return a summary: PDFs, extracted, skipped, documents in the store,
  flagged, retries, seconds, input and output tokens.
- `uv run ingest.py <folder> [--limit N]` runs it and prints the summary on one line.
```

**Run it in your terminal**, in your project folder. Five PDFs first, to check the store before you send 100:

```bash
uv run ingest.py invoice-pdfs --limit 5
```

**Checkpoint.** Five lines, one per PDF, then `5 extracted, 0 already stored, 5 documents in the store`. The first run waits while Chroma downloads its embedding model; later runs don't. Run it again: `0 extracted, 5 already stored`. The file name is the document id, so nothing is extracted or paid for twice.

## Step 4 · Upload all 100 in the browser (8 minutes)

### Prompt 4

```text
Create app.py: a Flask upload page for the invoice store at http://localhost:8000. One file, no templates folder
(use render_template_string). Follow AGENTS.md.

- GET / shows a form with one multi-file input (PDF only) and an "Upload and extract" button, a status line, the
  number of documents in the store, and a table of every document in the store, sorted by file: file, type,
  order id, order date, customer, email ("(none)" when empty), items with prices, total, and flags in red.
- POST /upload saves every uploaded PDF into invoices/ (use secure_filename), starts ingest_folder("invoices")
  from ingest.py in a background thread, and redirects to /. While it runs, the status line says
  "Extracting N / M" and the page refreshes itself every 3 seconds. When it ends, the status line shows the summary.
- Run it with app.run(port=8000).
```

**Run it in your terminal**, in your project folder:

```bash
uv run app.py
```

Open **http://localhost:8000**. Click **Choose files**, open `invoice-pdfs`, select all 100 (**Ctrl+A**, or **Cmd+A** on a Mac) and click **Upload and extract**. Watch the counter. When it stops, stop the app with **Ctrl+C** in the terminal.

**Checkpoint.** About 20 seconds later: `95 extracted, 5 already stored, 100 documents in the store` (the five from Step 3 were skipped). Two rows have red flags: the credit note and the invoice with no email. Scroll through the table: dates are all `YYYY-MM-DD`, prices are plain numbers, and `inv-087.pdf` (two pages) lists 22 items.

**See the vector database on disk.** Your 100 invoices now sit in a folder named `invoice_store/`, inside your project folder. Nothing in its name says Chroma, so it is easy to miss, and an editor that tracks git shows it greyed out (Prompt 1 put it in `.gitignore`).

**Run it in your terminal**, in your project folder (in Windows Command Prompt, type `dir invoice_store`):

```bash
ls invoice_store
```

Two entries: `chroma.sqlite3` (about 1 MB: the 100 invoice texts, their metadata and their embeddings) and one folder with a long random name, where Chroma keeps its search index. Now ask the database how long one invoice's embedding is:

```bash
uv run python -c "import store;print(len(store.collection().peek()['embeddings'][0]))"
```

`384`. Chroma turned every invoice into a list of 384 numbers, and that list is what a vector database stores. Step 5 finds the right invoices by comparing those lists with your question.

## Step 5 · Ask the invoices a question (6 minutes)

### Prompt 5

```text
Create ask.py: question answering over the invoice store (RAG). Follow AGENTS.md.

- Give Claude one tool, search_invoices(query, customer_name optional, month optional as YYYY-MM). It ranks every
  document in the collection by similarity to query (collection.query with n_results = the collection's count),
  keeps only those whose order_month equals month (a Chroma where filter) and whose customer_name contains
  customer_name (case-insensitive, in Python), and returns the top 10 with the file name, the extracted fields and
  the first 1,500 characters of the text.
- answer(question) runs the agentic loop with claude-haiku-5-5 (max_tokens 4096, at most 6 turns) and this system
  prompt, with today's date filled in:
  "Today is <YYYY-MM-DD>. You answer questions about Orderly's invoices. Use search_invoices, then answer ONLY from
  the documents it returns. Cite the file name of every document you use in square brackets, like [inv-066.pdf].
  A credit note is not an order. If the documents do not answer the question, say so."
  Print each search_invoices call with the files it returned. Return {"text": the answer, "sources": the returned
  file names that the answer cites}.
- `uv run ask.py "<question>"` prints the answer, then "Sources:" and the cited files.
```

**Run it in your terminal**, in your project folder:

```bash
uv run ask.py "Which orders did Mei Lin place in November?"
```

```bash
uv run ask.py "Did anyone return a wall mirror?"
```

```bash
uv run ask.py "Which invoice has a ceramic table lamp?"
```

**Checkpoint.** Three November orders, each with its file: ORD-5531 `[inv-006.pdf]`, ORD-5562 `[inv-062.pdf]` and ORD-5587 `[inv-093.pdf]`. Mei Lin's October orders (ORD-5501 on 1 October and ORD-5504 on 30 October) are not in the answer: the `month` filter on the field you extracted kept them out. Similarity alone can't tell 30 October from 3 November. The second question finds the credit note CN-0412.

The third is a search by meaning: of the 100 invoices, only `inv-066.pdf` (ORD-5501, Mei Lin Tan, 1 October) lists a ceramic table lamp, and the store ranks it first. Now the limit: ask for an order by its number and similarity search misses it, because an order number carries no meaning to compare. An exact ID needs an exact lookup. Step 6 builds that, and there you ask what was in ORD-5562.

> Why today's date in the prompt? Without it, our first run searched month `2024-11` and found nothing: Claude doesn't know what year it is.

## Step 6 · Plug the store into the support agent (10 minutes)

### Prompt 6

```text
Now replace the order lookup of the support agent with the invoice store. Follow AGENTS.md and CLAUDE.md.

1. In tools.py, rewrite lookup_order(order_id, customer_id) to read the order from the Chroma store (collection()
   from store.py) with a metadata filter: order_id AND document_type "invoice" (a credit note is never an order).
   Keep the same ToolFailure errors: not_found when no invoice has that order_id; permission when the invoice is
   not this customer's (compare the invoice's customer_email with the customer's email in backend.json; if the
   invoice has no email, compare the names). Return order_id, customer_id, item (the item names joined), items,
   amount (the invoice total), placed_at (the invoice's order_date), source_invoice (the file name), and status,
   damage_photo and eta from backend.json's orders (status "unknown", damage_photo false and eta null when
   backend.json does not have the order). Update its docstring in tools.py and in support_server.py.
2. tests/: lookup_order no longer returns the backend.json record. Update any test that expected that record,
   keep the error-category checks, add a test that ORD-5503 (only a credit note mentions it) is not_found, and make
   the lookup_order tests skip with the reason "run ingest.py first" when invoice_store/ does not exist.
3. Write test_invoices.py: live checks that each print PASS or FAIL, then "N/10 checks passed".
   - the store holds 100 documents
   - exactly one document is not an invoice: the ORD-5503 credit note, and it is flagged
   - ORD-5547 prints no email: its customer_email is "" and flagged, never invented
   - ORD-5558's email, printed only in the footer, is omar.haddad@example.net
   - every invoice's order_date is YYYY-MM-DD, and ORD-5501 (printed 01/10/2026) is 2026-10-01
   - ORD-5573, a two-page invoice, has all 22 items and total 5607.80
   - validate() rejects the date 05/12/2026 and the id "ORD 5544", and accepts a null email (no Claude call)
   - answer("Which orders did Mei Lin place in November?") cites the invoices of ORD-5531, ORD-5562 and ORD-5587
     and not those of ORD-5501 or ORD-5504 (find each file by its order_id metadata)
   - lookup_order("ORD-5501", "C-1001") returns amount 120.0 and the file that holds ORD-5501
   - lookup_order still raises permission for ORD-5502 with C-1001, and not_found for ORD-5503
4. Add one line to CLAUDE.md naming extract.py, store.py, ingest.py, app.py and ask.py, and saying to run
   `uv run test_invoices.py` after ingesting.
```

**Run it in your terminal**, in your project folder:

```bash
uv run test_invoices.py
```

```bash
uv run pytest -q
```

```bash
uv run test_agent.py
```

```bash
uv run agent.py "meilin@example.com here. What exactly was in order ORD-5562 and what did I pay?"
```

**Checkpoint.** `10/10 checks passed`, every unit test passes, and `test_agent.py` still says **9/9**: the agent refunds the $120 lamp, escalates the $780 desk and says the monitor arm has shipped, now reading each order from its invoice. The last run answers with the bedside table ($149) and floor lamp ($135), $284 in total, from `inv-062.pdf`, an order that was never in `backend.json`.

If a check fails, paste this:

```text
test_invoices.py has a failing check. Run uv run test_invoices.py, show me which check fails and why, and fix the
code, not the check. Then run it again.
```

## What you should see

From our run on 5 Dec 2026 (all of it is in `sample-output.txt`):

```
$ uv run ingest.py invoice-pdfs
inv-007.pdf  invoice     ORD-5547  2026-11-09 Hannah Low         1 item(s)    210.00  retries 0  flags: missing_customer_email
inv-041.pdf  credit_note ORD-5503  2026-10-12 Daniel Koh         1 item(s)     89.00  retries 1  flags: not_an_invoice:credit_note
inv-087.pdf  invoice     ORD-5573  2026-11-12 Kumar Pillai       22 item(s)  5607.80  retries 0  flags: -
...
100 extracted, 0 already stored, 100 documents in the store; 2 flagged, 1 retries, 16.5 s, 121,996 input + 21,825 output tokens
```

We checked all 100 against the answer key we built the PDFs from: **599 of 600 fields right** (99.8%). The one miss is worth a minute of class time. `inv-095.pdf` prints `02.11.2026`, Claude wrote `2026-02-11`, and **validation passed**, because `2026-02-11` is a perfectly good ISO date. Validation catches the wrong *format*, never the wrong *meaning*. That is why you still sample extractions for human review, by document type and by field, even when the accuracy looks perfect.

## On the exam

- **Forced tool + nullable fields (4.3).** `tool_choice` with a named tool guarantees JSON in your schema, but it doesn't make the values true. When a field can be absent, make it nullable, or Claude will fill it with something plausible.
- **Retry the format, not the facts (4.4).** Retry with the document, the failed extraction and the specific error when the format is wrong. When the data isn't in the document, a retry only invites a guess: leave it null and route it to a human (simulator Lab 22).
- **100 documents nobody is waiting for (4.5).** The Message Batches API costs half as much and returns within 24 hours. It suits the first pass; the few that fail validation go into a second, smaller batch with their errors. It doesn't suit anything a person is waiting for.
- **Exact ids use filters; meaning uses similarity.** `lookup_order` finds ORD-5501 with a metadata filter, not an embedding. `ask.py` uses similarity for the words and a filter for the month.

## Run it

From your project folder. Run them yourself in a terminal, or paste one into your coding tool's chat as "Run: <command> and show me the output."

| What | Command |
|---|---|
| Extract one PDF, no store | `uv run extract.py invoice-pdfs/inv-074.pdf` (the order block is printed sideways) |
| Ingest a folder (skips PDFs already stored) | `uv run ingest.py invoice-pdfs` |
| The upload page | `uv run app.py`, then http://localhost:8000 |
| Ask a question | `uv run ask.py "your question"` |
| The ten live checks | `uv run test_invoices.py` |
| Unit tests, then the agent's nine live checks | `uv run pytest -q`, then `uv run test_agent.py` |
| Start again with an empty store | delete the `invoice_store/` folder, then ingest again |

**Try this.** Ask `uv run ask.py "What did Chen Yu buy?"`. One of his four invoices, `inv-074.pdf`, prints his name in capitals and the order block sideways; the answer still lists it: ORD-5539, a S$1,890 sofa.

## Explain it back (with your trainer)

- **1.** `inv-007.pdf` has no customer email, yet its footer prints `accounts@orderly.example.com`. What stopped Claude from using it: the schema, `validate()`, or both?
- **2.** Why does the credit note's negative price get a retry, while the missing email doesn't?
- **3.** `lookup_order` filters on `order_id` and `document_type`. What would go wrong if it used `collection.query` with the order id as the query text?
- **4.** Validation passed on `inv-095.pdf` with the wrong month. What would catch that in production?

## Troubleshooting

| You see | Fix prompt |
|---|---|
| `Cannot convert Python object to MetadataValue` | "Chroma metadata takes no None and no lists: store absent values as "" and items as a JSON string (AGENTS.md)." |
| `temperature: Extra inputs are not permitted` | "Haiku 5.5 rejects temperature, top_p and top_k. Remove them." |
| The first ingest seems to hang | Chroma is downloading its embedding model (about 80 MB). Wait; it happens once. |
| `Address already in use` on port 8000 | Stop the other `app.py` with Ctrl+C, or: "Run the app on port 8001." |
| The upload page shows nothing after Upload | "Start ingest_folder in a background thread and make the page refresh every 3 seconds while it runs." |
| `Could not connect to tenant default_tenant` while uploading | "Open the Chroma PersistentClient once in store.py and reuse it (lru_cache)." |
| The upload page gives error 500: `'builtin_function_or_method' object is not iterable` | "In the template, write r['items'], not r.items: Jinja reads r.items as the dict method." |
| You can't find the Chroma database file | It is the folder `invoice_store/` in your project folder (an editor that tracks git greys it out: it is in `.gitignore`), and the file inside is `chroma.sqlite3`. Run `ls invoice_store` (`dir invoice_store` in Windows Command Prompt). No folder? Run `uv run ingest.py invoice-pdfs` from your project folder. |
| `ask.py` finds nothing for a month | "Put today's date in the ask.py system prompt." |
| An email that isn't in the PDF | "The customer_email field must be null when the document prints none. Never use Orderly's own address." |
| `pytest` fails on `lookup_order` tests | Run `uv run ingest.py invoice-pdfs` first: the tests read the store. |
| `test_agent.py` no longer says 9/9 | "lookup_order must still return status, damage_photo and eta from backend.json, and keep the ToolFailure categories." |
