# n8n AI Workflows

Four working [n8n](https://n8n.io) automations: two monitoring workflows that run on a schedule, an AI workflow that uses Claude agents to write and judge prompts, and a side-by-side test of Claude and Gemini.

They run on my own self-hosted n8n (Docker + Postgres), and every file here can be imported into any n8n instance.

| Workflow | What it does | Key techniques |
|---|---|---|
| [Website uptime monitor](#1-website-uptime-monitor) | Checks a list of websites every 15 minutes, emails when one goes down, and logs how long each outage lasted | Loops, HTTP status checks, state stored in data tables, branching by state |
| [Page change monitor](#2-page-change-monitor) | Watches a web page and emails when its content changes, listing which products were added or removed | Content fingerprinting, change detection, JavaScript Code nodes |
| [Prompt Lab](#3-prompt-lab) | Three Claude agents each write a prompt for your goal in a different style, then a fourth agent picks the best one | Multi-agent AI, parallel branches, structured output parsing |
| [Claude vs Gemini](#4-claude-vs-gemini) | Sends one prompt to Claude and Gemini at the same time and shows both answers side by side | Two AI providers, parallel branches, merging results, model routing |

---

## 1. Website uptime monitor

![Website uptime monitor workflow](screenshots/website-uptime-monitor.png)

**How it works**

1. Every 15 minutes, it reads the list of sites from the `monitored_websites` data table.
2. It loops over each site and sends a request (5-second timeout).
3. It checks the `website_downtime_log` table for an open outage on that site, then routes:
   - **New outage:** the site failed and no outage is open → log the start time and send an email.
   - **Recovered:** the site is back and an outage is open → close it and record the total downtime (e.g. `1h 25m`).
   - **No change:** do nothing.

Because outages are stored as open/closed records, you get **one** alert per outage instead of one every 15 minutes.

**Data tables needed**

| Table | Columns |
|---|---|
| `monitored_websites` | `website_url` |
| `website_downtime_log` | `website_url`, `status`, `down_at`, `up_at`, `total_downtime` |

## 2. Page change monitor

![Page change monitor workflow](screenshots/page-change-monitor.png)

Built to watch the [Splice plugins page](https://splice.com/plugins), but it works for any page where you want to know when something new appears.

**How it works**

1. Every 15 minutes, it downloads the page.
2. A Code node strips scripts, styles and tags, then makes a **fingerprint** (hash) of the visible text and extracts the list of product titles.
3. It compares the fingerprint with the last snapshot in the `page_snapshots` table:
   - **First run:** saves a baseline.
   - **Changed:** works out which products were **added** and **removed**, updates the snapshot, and emails a summary.

**Data table needed:** `page_snapshots` with columns `website_url`, `content_hash`, `last_changed`, `products_json`.

## 3. Prompt Lab

![Prompt Lab workflow](screenshots/prompt-lab.png)

Type a goal into the chat (for example, *"a prompt that turns meeting notes into action items"*) and get back the best prompt, with the reasoning.

**How it works**

1. The **Chat Trigger** sends your goal to three AI agents running in parallel, each powered by Claude:
   - **Role-play:** gives the AI a persona, scene and tone.
   - **Concise:** one clear, short instruction.
   - **Detailed:** context, constraints, steps and output format.
2. **Wait for All Candidates** collects the three prompts.
3. **Best Prompt Evaluator**, a fourth Claude agent, compares them against your goal. A **structured output parser** forces its answer into `{ best_prompt, reason }`.
4. The result is saved to the `prompt_results` table and shown in the chat with all three candidates.

**Data table needed:** `prompt_results` with columns `goal`, `best_prompt`, `reason`.

## 4. Claude vs Gemini

![Claude vs Gemini workflow](screenshots/claude-vs-gemini.png)

One question, two models, one table. Use it to decide which model fits which job before you build it into a bigger workflow (**model routing**).

**How it works**

1. **Prompt** holds the question. Change it and click **Execute workflow**.
2. The question goes to two branches at the same time:
   - **Ask Claude** uses Claude Haiku 5.5 (fast and cheap).
   - **Ask Gemini** uses Gemini Flash.
3. Each answer is labelled, then **Join answers** puts them in the same row.
4. **Side by side** adds the prompt, a word count for each answer and the time asked.

**Example result** for *"In 3 short sentences: what could an AI automation do for a small music studio?"*

![Claude vs Gemini result](screenshots/claude-vs-gemini-result.png)

Claude focused on admin work (bookings, invoices, tagging files); Gemini leaned towards audio tasks (cleanup, stem separation, first-pass mixing).

**Credentials needed:** Anthropic (Claude API key) and Google Gemini (free key from Google AI Studio). No data tables.

---

## How to use these

1. In n8n, go to **Workflows → Import from file** and choose a file from [`workflows/`](workflows/).
2. Create the data tables listed above (**Overview → Data tables**), then open each data table node and select your table.
3. Add your own credentials:
   - **SMTP** for the email nodes (Send Email). With Gmail: host `smtp.gmail.com`, port 465, SSL on, user = your Gmail address, password = a Gmail **app password** (needs 2-Step Verification). Replace `you@example.com` with your address.
     - Why not the Gmail node? On self-hosted n8n it needs your own Google Cloud OAuth app, and in testing mode Google expires that login every 7 days. An app password doesn't expire.
   - **Anthropic** (Claude API key) for Prompt Lab and Claude vs Gemini. You can also swap in a local model through the Ollama Chat Model node.
   - **Google Gemini** (API key from Google AI Studio) for Claude vs Gemini.
4. For the monitors, add rows to `monitored_websites` and publish (activate) the workflow.

## Built with

n8n (self-hosted in Docker with Postgres) · Claude API · Gemini API · JavaScript Code nodes · Gmail SMTP · n8n data tables

## Author

**ZAINSHAZ (Zilla)** · [github.com/zain-zilla](https://github.com/zain-zilla)
