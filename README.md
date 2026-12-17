# RyvSoft AI — AI agent, AI workspace, AI Reporting and AI Flows inside Dynamics 365 Finance & Operations (D365 F&O)

> **RyvSoft AI** by [RyvSoft](https://ryvsoft.com) is the AI agent that lives **inside** Dynamics 365 Finance & Operations: it does the work, not just answers. It runs as X++ on your F&O server, with no portal and no copy of your data, sees only what the signed-in user may see, and saves nothing until the user clicks **Confirm**.
>
> This repository contains documentation and screenshots only. The software itself is not distributed here.
>
> *RyvSoft AI was previously called RyvFnoAI; this repository keeps its original address.*

![Platform](https://img.shields.io/badge/platform-Dynamics%20365%20F%26O-0078D4)
[![Microsoft AppSource](https://img.shields.io/badge/Microsoft%20AppSource-available-0078D4)](https://marketplace.microsoft.com/en-us/product/ryvsoft.ryvsoft-ai)
![Status](https://img.shields.io/badge/status-1.6%20released-brightgreen)
![Version](https://img.shields.io/badge/version-1.6.1.0-blue)
![AI Flows](https://img.shields.io/badge/new-AI%20Flows-orange)
![Providers](https://img.shields.io/badge/LLM-Anthropic%20Claude%20(tested)%20%7C%20OpenAI%20(tested)%20%7C%20Azure%20OpenAI%20(preview)-6E40C9)
![License](https://img.shields.io/badge/license-proprietary-lightgrey)

![RyvSoft AI: an AI agent that lives inside Dynamics 365 Finance & Operations](media/visuals/v01-cover.jpg)

🛒 **Now available on Microsoft AppSource:** [RyvSoft AI on Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/ryvsoft.ryvsoft-ai)

🌐 **Product page:** [ryvsoft.com/ryvsoft-ai](https://ryvsoft.com/ryvsoft-ai/) · [What's new](https://ryvsoft.com/ryvsoft-ai/whats-new/) · ✉️ [yevgenii@ryvsoft.com](mailto:yevgenii@ryvsoft.com)

🔗 **RyvSoft on LinkedIn:** [linkedin.com/company/ryvsoft](https://www.linkedin.com/company/ryvsoft/)

📰 **Articles:** [I Built an AI Agent That Lives Inside Dynamics 365 Finance & Operations](https://www.linkedin.com/pulse/i-built-ai-agent-lives-inside-dynamics-365-finance-heres-romanov-4ohlf/) · [Two desktop boxes, one 235B model: a private AI server for on-premises Dynamics 365 F&O](https://www.linkedin.com/pulse/two-desktop-boxes-one-235b-model-what-private-ai-server-romanov-5mjwf/)

### ▶️ See it work (16 seconds)

A credit controller asks which customers are more than 60 days overdue; the answer comes from live F&O data in the side panel, next to the open form.

[![RyvSoft AI answering a question about overdue customers in the AI Bot side panel of Dynamics 365 F&O](media/demo/ryvsoft-ai-demo-poster.jpg)](https://ryvsoft.com/ryvsoft-ai/#demo)

<sub>Plays on [ryvsoft.com/ryvsoft-ai](https://ryvsoft.com/ryvsoft-ai/#demo) · [download the video](media/demo/ryvsoft-ai-demo.mp4) · Contoso demo data (USMF).</sub>

### ▶️ Need a report? Just ask (55 seconds)

A short look at RyvSoft AI: a standard F&O report asked for in the chat and returned as a PDF.

[![Need a report? Just ask. The AI Bot side panel of Dynamics 365 F&O with a request for the customer balance list as a PDF](media/demo/ryvsoft-ai-report-ask-poster.jpg)](https://youtu.be/B69qELq7su0)

<sub>Plays on [YouTube](https://youtu.be/B69qELq7su0) and on [ryvsoft.com/ryvsoft-ai](https://ryvsoft.com/ryvsoft-ai/#minute) · in the report scene the chat is a real recording, edited for length; the PDF is the same report from an earlier run.</sub>

> **Status: Released (1.6; current update 1.6.1.0).** The agent loop runs entirely on the F&O server: steps are shown live while it works, long tasks can move to a background batch job so the browser can be closed, and every change is confirmed in X++. New in 1.5: [AI Bot access by security role](docs/RELEASE_NOTES.md): give tools, agents, tables and knowledge to a role once, limited to the companies the role is assigned for, instead of setting up every user; agent library export and import as one JSON file with no length limit; standard F&O reports as PDF, Excel, Word or CSV in the chat; and AI workspace page sharing, buttons, and trend, pie, pivot and record card widgets. New in the 1.4 update: the [agent activity log](docs/RELEASE_NOTES.md), which records every session, so an administrator sees who asked the agent what, what it did and what changed, and knowledge base access per user. New in 1.4: AI Reporting, which fills your own Excel, XML, JSON, CSV and text templates with F&O data and adds an **AI Reports** button to the forms whose records feed a report, agents in the Agent Library that help build workspace pages and reports, and the [External API](#external-api), so your own systems can ask the agent the way your people do. New in 1.3: scheduled agent runs (an agent works through the batch queue on a schedule or on demand, reports in the morning and leaves any change waiting for one Confirm), linked workspace widgets (select a row in one block, the linked blocks follow), and a clear answer when the admin has switched a tool off for an agent. New in 1.2: a background job that changes data runs from a plan the user approves before launch, form actions run on the server without opening the form in the user's browser, and the AI workspace lets you build your own pages from F&O data. The **Anthropic Claude** (including Anthropic-compatible APIs) and **OpenAI** providers are tested end to end; the **Azure OpenAI** provider is implemented and in validation. We are onboarding the first pilot customers — see [Licensing](#licensing).

> **New in 1.6.** **[AI Flows](#ai-flows)**: automation inside F&O with triggers, F&O data and operations, approvals, transactions (ttsbegin / ttscommit / ttsabort), e-mail, HTTP and AI blocks. Access rights through standard F&O security: table, field, record level security (XDS) and company checks in the agent's tools, widgets and reports, and a clerk and an administrator role for each tool. Lower model cost: the provider's prompt cache keeps the tools, system prompt and history, and every model call's token use is in the activity log. See the [release notes](docs/RELEASE_NOTES.md).

---

## Why native matters

| | |
|---|---|
| **Inside F&O, not next to it** | X++ on the AOS, installed as a standard F&O package. No portal, no middleware, no data copy, no new service for your security team to approve |
| **Does the work** | The agent prepares the change and shows what, where and why. Nothing is saved until the user clicks **Confirm**, enforced in X++. Eight ready-made agents for real finance and operations work, Agent Architect to help your admins build your own, and agents that help build workspace pages and reports |
| **Sees only what the user sees** | Every tool call runs with the signed-in user's roles and companies, plus per-user allow-lists for tools and agents |
| **Cloud or on-premises, your model** | Runs wherever your F&O runs. Pick Anthropic Claude, OpenAI, Azure OpenAI, or a model server in your own network |
| **Built for partners** | Microsoft partners and F&O implementers add an AI offer to their practice without building one, extend it with their own tools and agents, and keep their implementation services |

## What it is

RyvSoft AI is a model for **Microsoft Dynamics 365 Finance & Operations**, built as a standard ISV-style extension, that embeds a tool-using AI agent directly into the D365FO web client. Users talk to their ERP in plain language; the agent decides which tools to call, runs them inside the AOS under the user's own security context, and answers with real data.

It is not a chatbot bolted onto an export. It runs natively in X++, next to your data.

```
"Show me all open sales orders for customer US-001 over 10,000 USD"
"Why is vendor invoice VI-00451 stuck? Check the workflow and the matching status"
"Export overdue customer invoices for USMF to Excel, grouped by collector"
"Create a new customer Contoso Ltd with payment terms Net30"   ← you confirm in the panel
"Export all tax transactions for USRT to Excel"                 ← runs as a batch job, file appears in the chat
```

## Key characteristics

| | RyvSoft AI |
|---|---|
| **Runs inside D365FO** | Native X++ model, no middleware server to host; the whole agent loop runs on the AOS, works in cloud and on-premises environments from 10.0.49 (10.0.45 to 10.0.48 with a package built for your version) |
| **Live steps and background runs** | Every step (which tool, which table, what it found) appears in the panel while the agent works; long tasks move to a standard F&O batch job after your confirmation, so you can close the browser and come back to the result |
| **No extra subscriptions** | No Copilot Studio, Copilot Credits, Microsoft 365 Copilot, Power Platform integration or Dataverse required, just an API key from the model provider you choose |
| **A side panel, not another screen** | Opens from the settings (gear) menu on any page, next to the form you are working in; the agent can read the open form and the selected record |
| **Bring your own model** | Anthropic Claude and OpenAI (tested), Azure OpenAI (in validation) — switch providers in one parameter |
| **Acts, not only answers** | 38 built-in tools: query, look up, count, explore table relations, create / update / delete records (one by one or in bulk), work through a form's own business logic, run multi-step X++ operations, open forms, switch company, export files, generate reports, run batch processing |
| **Nothing is written without your click (by default)** | Record, form and class tools prepare a change and show the exact preview in the panel; only your **Confirm** saves it, enforced in X++. The live-form recorder is off by default. If the record changed after the preview, nothing is saved and you get a fresh preview. Bulk changes ("block all customers in group 30") need one confirmation |
| **Large exports, the standard way** | Exports of hundreds of thousands of rows run as a standard F&O batch job (CSV, zipped CSV, or Excel split across sheets); the file is attached to the chat session and downloaded from the panel. Tested with 270,000+ rows |
| **Files and voice in the chat** | Attach an image, PDF, Word or Excel file, or a text file such as CSV, JSON or XML, to your question (for example, a scanned invoice to check against F&O); long files are read in parts. Speak instead of typing with the microphone button. Reports and exports appear in a *Files* list in the panel |
| **Granular control** | Per-user allow-lists for **tools** and **agents** on top of standard D365FO role security; table checks in the record, SQL and file export tools, including joins, comma lists, subqueries and CTEs (field checks from 1.6). The [release notes](docs/RELEASE_NOTES.md) list the known limits |
| **Extensible by partners and customers** | Build your own tools without changing RyvSoft AI code: in X++ in your own model, registered through a published extension point, or as an MCP server in any language (Jira, Confluence, GitHub, internal APIs work the same way). Custom and remote tools appear next to the built-in ones and follow the same per-user permissions |
| **Knows your company** | Built-in knowledge base with semantic search (RAG): upload policies, procedures, manuals; the agent cites them in answers |
| **Multi-agent** | Define specialised agents (AP clerk, inventory analyst, month-end closer) with their own instructions and tool sets; agents can delegate to each other |
| **Remembers each user** | Per-user memory built into the panel: the agent learns how each person works ("our fiscal year ends in March", "always show amounts in EUR") and uses it in every new session; users can review and delete what it remembers |
| **Learns your environment in one click** | *Initialize knowledge* scans your environment's metadata, including your own customisations and extensions, and turns it into instructions for the agent, so it understands your system from day one. Only metadata (names of tables, fields, classes) is sent to the model, not business data |
| **See who did what** | The agent activity log records every request, tool call, denied tool and proposed change with its outcome (confirmed, cancelled, rejected, failed, expired), for chats, scheduled runs, External API calls and the AI workspace. Administrators filter by user, agent, company or event, open the whole session, and jump to the changed record |
| **Engineering quality** | Encrypted API keys, sensitive fields excluded from data entities, private chat sessions, retention batch job, 0 compile errors / 0 BP errors |

## What it covers

| D365FO area | Status |
|---|---|
| Read data, aggregations, metadata, table relations | ✅ Built-in tools |
| Create / update / delete records with validation, single or bulk | ✅ Confirmed in the panel, enforced in code; enabled per user |
| Work through a form's own business logic | ✅ Built-in tools |
| Open forms, read the open form and selected record | ✅ Built-in tools |
| Files: exports (incl. large batch exports), reports, downloads | ✅ Built-in tools |
| Files you attach to the chat (image, PDF, Word, Excel, CSV and other text files) | ✅ Built-in |
| Reports in your own templates (Excel, XML, JSON, CSV, text), run from the record's form | ✅ AI Reporting |
| Company knowledge (policies, procedures, manuals) | ✅ Knowledge base with semantic search |
| Posting, workflow submission, number sequences | 🧪 Multi-step operations, guided by the knowledge base |
| Standard F&O (SSRS) reports as PDF, Excel, Word or CSV, in the chat or in batch | ✅ With the user's own rights on the report |
| Attachments stored on F&O records (read a PDF attached to an invoice, attach a file to a record) | 🗺 Roadmap |
| Your own tools | ✅ X++ extension point or MCP servers |

✅ available · 🧪 working, being validated · 🗺 planned

## See it in action

![Side panel next to a live D365 form](media/visuals/v07-side-panel.jpg)

<table>
<tr>
<td width="50%"><img src="media/16-confirm-card.jpg" alt="Confirm card: the AI Bot shows the exact change before anything is saved"><br><sub><b>Confirm before any change</b> — the exact field, current and new value; nothing is saved until the user clicks Confirm</sub></td>
<td width="50%"><img src="media/15-module-menu.jpg" alt="The RyvSoft AI module in the F&O navigation pane"><br><sub><b>The RyvSoft AI module</b> — workspace, setup, periodic tasks and chat sessions in one place</sub></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src="media/visuals/v02-tool-calls.jpg" alt="The agent works out the data model on its own"></td>
<td width="50%"><img src="media/visuals/v03-agent-rag.jpg" alt="Answers grounded in your own company policy"></td>
</tr>
<tr>
<td><img src="media/visuals/v04-agents.jpg" alt="Build specialised agents"></td>
<td><img src="media/visuals/v05-governance.jpg" alt="Per-user control over every tool and agent"></td>
</tr>
<tr>
<td><img src="media/visuals/v06-mcp.jpg" alt="Plug in any MCP server"></td>
<td></td>
</tr>
</table>

<details>
<summary><b>More screenshots</b> (setup forms, knowledge base, RAG settings, sessions)</summary>

<table>
<tr>
<td width="50%"><img src="media/02-chat-tool-calls.jpg" alt="Agent calling tools"><br><sub><b>Agentic tool use</b> — the agent inspects tables and enums, builds a query and runs it</sub></td>
<td width="50%"><img src="media/10-agent-rag-answer.jpg" alt="Specialised agent answering from the knowledge base"><br><sub><b>Specialised agent + knowledge base</b> — "AP Specialist" answers from the company AP policy (RAG)</sub></td>
</tr>
<tr>
<td><img src="media/08-agent-setup.jpg" alt="Agent setup"><br><sub><b>Agents</b> — custom instructions and iteration budget per agent</sub></td>
<td><img src="media/09-user-agent-access.jpg" alt="Assigning agents to users"><br><sub><b>Access setup</b> — grant agents and tools per user or per security role</sub></td>
</tr>
<tr>
<td><img src="media/04-user-setup.jpg" alt="Per-user tool access"><br><sub><b>Tool access</b> — each built-in tool can be switched on/off per user</sub></td>
<td><img src="media/05-mcp-server.jpg" alt="MCP server"><br><sub><b>MCP servers</b> — connect, test, sync remote tools</sub></td>
</tr>
<tr>
<td><img src="media/07-knowledge-base.jpg" alt="Knowledge base"><br><sub><b>Knowledge base</b> — manual text, files or URLs, indexed into chunks</sub></td>
<td><img src="media/06-rag-settings.jpg" alt="Semantic search settings"><br><sub><b>Semantic search (RAG)</b> — embeddings, top-K, similarity threshold</sub></td>
</tr>
<tr>
<td><img src="media/03-parameters-connection.jpg" alt="Provider parameters"><br><sub><b>Provider</b> — Azure OpenAI, OpenAI or Anthropic; key stored encrypted</sub></td>
<td><img src="media/12-chat-sessions.jpg" alt="Chat sessions"><br><sub><b>Chat sessions</b> — private per user, resumable, retention clean-up job</sub></td>
</tr>
</table>

</details>

## AI workspace

Build an F&O page by describing each block in plain words — no developer needed. Add a block, write what it should show ("open sales orders with customer and requested ship date, top 20"), check the real rows and accept: the block then runs from live data. Next to the page, the AI Bot answers the follow-up question about the same data.

- **Opens instantly** — a block is prepared once and then runs from data; opening the page costs no AI call.
- **You see real rows first** — nothing is saved until you have seen and accepted the rows the block will show.
- **Not everything needs AI** — classic KPI tiles and grids sit on the same page.
- **Linked blocks (new in 1.3)** — select a row in one block and the blocks linked to it show that record's data (master–detail).
- **New cards (1.5)** — trend by day, week, month, quarter or year; pie and donut; pivot with heat map and totals; KPI with period, change, sparkline and target; record card with totals. Click a bar, slice or pivot cell and the linked blocks filter to it.
- **Buttons and sharing (1.5)** — buttons open the selected record in its form, ask the agent about it in a new chat or export a grid to CSV. A page can be shared with users, a security role or everyone; viewers see it read-only with their own data rights and can make a copy.
- **Rights checked when data is read** — each block checks the user's rights to its tables (and from 1.6 to its fields) and reads with record level security, cloud or on-premises.
- **Switched on by an administrator** — AI blocks and action buttons are off until an administrator turns on **Enable preview widget types** in the AI Bot parameters.

**▶️ See it work (27 seconds):** open a desk page, add a block by typing *"Bar chart: how many open invoices each customer has"*, check it and save, then ask the AI Bot about customer US-001.

[![RyvSoft AI workspace: a Collections desk page with an invoices grid and a bar chart of open invoices per customer, built from one-sentence descriptions](media/demo/ryvsoft-ai-workspace-poster.jpg)](https://ryvsoft.com/ryvsoft-ai/#workspace)

<sub>Plays on [ryvsoft.com/ryvsoft-ai](https://ryvsoft.com/ryvsoft-ai/#workspace) · [download the video](media/demo/ryvsoft-ai-workspace.mp4) · Contoso demo data (USMF).</sub>

| A sales desk from four sentences | Then ask the AI Bot about what you see |
|---|---|
| ![RyvSoft AI workspace in Dynamics 365 F&O: KPI tile, donut, bar chart and grid built from plain-language descriptions](media/13-ai-workspace-sales-desk.jpg) | ![RyvSoft AI workspace with the AI Bot side panel answering a question about customer US-003](media/14-ai-workspace-with-bot.jpg) |

*Dev environment, Contoso demo data (USMF).*

## AI Reporting

Fill your own file templates with F&O data, without a developer: Excel workbooks, XML, JSON, CSV and text files.

- **Data, template, layout** — choose the tables (or a data provider or SQL query), upload the template, and say which value goes into each cell or element; **Match by name** fills every cell whose name matches a column or question.
- **Draft, test, publish** — the Readiness tab shows what is missing; preview the report on a record, then publish the version people and agents run.
- **Derived reports** — a variant takes its whole format from another report and keeps only what it changes.
- **Run it where the record is** — an **AI Reports** button appears on the F&O forms whose records feed a report and runs the published report for the selected record; every run is kept with its file.
- **Help in the chat** — the AI Reporting agents of the Agent Library explain, debug and build reports.

## AI Flows

*New in 1.6.* Automation inside F&O in the style of Power Automate: a flow reacts to a trigger, reads and changes F&O data, asks people for approval, calls services and AI, and keeps a history of every run. **Navigation:** RyvSoft AI > Workspaces > AI flows.

- **Triggers** — start manually, on a schedule (standard recurrence), on a standard F&O business event, when a record changes (any table; one run per change or collected into one run), after a sales invoice is posted, or when another flow calls it. A trigger can have a start condition and a limit on runs at the same time.
- **Blocks** — read, create, update and delete F&O records; run F&O operations and reports (PDF, Excel, Word, CSV); condition, switch, for each, repeat until, try, variables, parse JSON, wait; compose, select, filter, join, CSV and HTML tables, XML; create files and attach them to records; ask for approval; send e-mail, notify, HTTP request; AI block; call another flow, end, terminate.
- **Transactions** — **ttsbegin**, **ttscommit** and **ttsabort** save the changes of several blocks together or none of them, as in X++. An error inside a transaction rolls everything back and the flow continues on the *failed* path. Every path is checked before a flow can be activated.
- **Safe changes** — each flow has a change mode: *Approval* (default: every change waits for a person), *Direct* or *Read only*. A flow runs as its run-as user and sees and changes only what that user may.
- **Who starts a flow** — an access list per flow (users or security roles); people on it start the flow in **Start flows and see runs**, and the flow runs as them.
- **Run history** — every run with its steps, outputs and messages, with Retry and Resubmit; failed runs and approvals waiting for you have their own tiles.
- **Design** — a drag-and-drop designer with checks, values from earlier blocks and formulas; in the chat, the AI flow designer agent builds and test-runs a draft (a test run changes nothing) that a person activates.

## Capabilities at a glance

**Data** — natural-language queries across any table the user is allowed to see, record lookup, counts and aggregates, relation exploration, field-level reads.

**Changes** — create, update and delete records, one by one or in bulk, through a preview and a Confirm button in the panel that is enforced in X++; stale previews are rejected.

**Navigation & context** — read the form you have open and the selected record, find menu items and open forms, search labels and metadata, inspect table fields and enum values, read the current form context, switch legal entity.

**Output** — CSV / Excel / file export, generated reports, task-recorder assistance.

**Reasoning** — planning (to-do / think tools), long-running multi-step workflows (configurable iteration budget per agent), automatic context compaction for long conversations.

**Knowledge** — documents from manual text, files or URLs; chunking, embeddings, cosine-similarity retrieval; auto-retrieve per message or on demand.

**Integration** — your own X++ tools registered through an extension point; MCP client with Bearer / API-key auth and per-user credentials; a JSON web service for calling the agent from your own systems (see [External API](#external-api)).

## External API

Your portal, service desk, chatbot or workflow tool can ask RyvSoft AI the same questions your people ask in F&O, through a standard F&O web service secured by Microsoft Entra ID.

- **Answers, files and follow-ups**: the answer, what the agent did, and the files it produced; a follow-up question continues the same conversation.
- **Now or in the background**: wait for the answer, follow the agent step by step, or run a long task as an F&O batch job.
- **Same security as the chat**: every call runs with the permissions of one F&O user. The API is off until an administrator turns it on.
- **No silent changes**: read-only by default; if allowed, the agent only proposes a change and a person confirms it in F&O.

![A system sends a question as JSON; RyvSoft AI answers from live F&O data](media/17-external-api.jpg)

See [External API](docs/EXTERNAL_API.md).

## Agent Library

Sixteen ready-made agents, imported as one library file (**Periodic tasks > Agent library > Import library**) or through Data management: **Credit & Collections**, **AP Invoice Check**, **Master Data Quality**, **Sales Order Desk**, **Inventory**, **Period Close Assistant**, **Ledger Trail & Reconciliation** and **F&O Helpdesk**, each with its reports; **Agent Architect**, which helps your administrators design an agent for your own process; and agents for the AI workspace and AI Reporting (**AI Block Setup**, **AI Workspace Designer**, **AI Reporting Designer**, **AI Reporting Assistant** and three read-only helpers). See the [Agent Library](docs/AGENT_LIBRARY.md).

## Licensing

- Annual subscription per **production environment**, with plans by the number of agent users; sandbox, test and development environments are included
- No per-user Microsoft Copilot licences, no Copilot Studio or Power Platform capacity
- AI model usage always runs on your own provider key (in evaluation, pilot and production) and is billed by the provider directly: typically from under a cent to a few cents per question, depending on the model
- 30-day free evaluation licence in your sandbox, with your own model key; founding-customer terms for the first pilot customers
- From 1.6 the full edition is activated with a licence key for your Microsoft Entra tenant, with its dates and number of users. It is entered on the License page of the AI Bot parameters and checked inside your environment; nothing is sent to RyvSoft. More users than licensed shows a warning and never stops anyone. Without a valid key only RyvSoft AI stops; the rest of F&O is not affected
- Partner programme for Microsoft partners and F&O implementers

Pricing and partner terms on request (see [Contact](#contact)).

## Security model

- Six duties out of the box: **AI Bot administrator** (configure everything), **AI Bot clerk** (use the chat, own setup and workspace pages), **View the AI workspace**, **Maintain AI Reporting definitions**, **Run AI Reporting reports** and **AI Bot external access**.
- Access setup per user or per security role: which tools, agents, tables and knowledge base documents the AI may use. A role's agents work only in the companies the role is assigned for, a role that lists nothing gives nothing, and non-administrators can set up only roles they hold. A ready-made **AI Bot access administrator** role maintains it.
- Runtime authorization check before **every** tool call: tool enabled → agent allowed → table allowed.
- API keys stored encrypted; keys and system prompts are never exposed through OData or DMF. Agent instructions are exported only through the agents entity, which is for administrators.
- Chat sessions are private — a user can only see their own conversations.
- Agent activity log for administrators: who asked what, which tools ran, which were denied, and every change with its outcome. Retention is set in the parameters and applied by a batch job.
- In the chat, the agent works as the signed-in user. Its record, SQL and file export tools check that user's rights to tables and fields. The [release notes](docs/RELEASE_NOTES.md) list the known limits.
- From 1.6: a clerk and an administrator role for each tool, plus **RyvSoft AI clerk** and **RyvSoft AI administrator** for everything; table rights through the menu items F&O uses; record level security and company access in SQL; buttons checked as menu item rights.

## Requirements

- Dynamics 365 Finance & Operations **10.0.49 or later**: cloud (developer, sandbox, production) or on-premises. For 10.0.45 to 10.0.48, RyvSoft builds the package for your version on request.
- Outbound HTTPS from the AOS to the model provider, or a model server in your own network with an Anthropic- or OpenAI-compatible API
- An API key for Anthropic Claude or OpenAI (both tested), or Azure OpenAI (preview)
- Optional: an embeddings endpoint (for the knowledge base), MCP servers

Dependencies on standard models only: ApplicationPlatform, ApplicationFoundation, ApplicationSuite, ApplicationCommon, Directory. No overlayering, no changes to Microsoft code.

## Availability

RyvSoft AI is available on [Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/ryvsoft.ryvsoft-ai); use **Contact me** on the listing to request a demo or an evaluation.

It is packaged as a standard **D365FO deployable package** (binary only). It is not publicly distributed; evaluation builds are shared only on request and under a written agreement.

The [installation guide](docs/INSTALLATION.md) describes how a build is deployed and configured.

## Documentation

- [Installation](docs/INSTALLATION.md) — deploy the package, first-time setup
- [Functional guide](docs/FUNCTIONAL_GUIDE.md) — parameters, users, agents, MCP, knowledge base, batch jobs, troubleshooting
- [Agent Library](docs/AGENT_LIBRARY.md) — ready-made agents and their reports
- [External API](docs/EXTERNAL_API.md) — call the agent from your own systems
- [Release notes](docs/RELEASE_NOTES.md) — what's new and the upgrade steps

## Roadmap

- More agents in the [Agent Library](docs/AGENT_LIBRARY.md) (tax reporting preparation, bank reconciliation)
- Microsoft Teams front-end
- Usage analytics and cost dashboard per user / agent

## Contact

A live demo on Contoso data, a 30-day evaluation in your sandbox, licensing for your organisation, or the partner programme for your F&O practice: get in touch.

Yevgenii Romanov, RyvSoft — [yevgenii@ryvsoft.com](mailto:yevgenii@ryvsoft.com) · [ryvsoft.com/ryvsoft-ai](https://ryvsoft.com/ryvsoft-ai/) · [Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/ryvsoft.ryvsoft-ai) · [RyvSoft on LinkedIn](https://www.linkedin.com/company/ryvsoft/)

## License

Proprietary software. © 2026 Yevgenii Romanov. All rights reserved.
This repository contains documentation only. Source code is not published and is not licensed for redistribution, decompilation or reverse engineering. See [LICENSE](LICENSE).

*Microsoft, Dynamics 365 and Azure are trademarks of the Microsoft group of companies. RyvSoft AI is an independent product and is not affiliated with or endorsed by Microsoft.*
