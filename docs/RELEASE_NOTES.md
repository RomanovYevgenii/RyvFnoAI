# RyvSoft AI — Release Notes

## 1.6 (December 2026), current update 1.6.1.0

> Version 1.6 is the current release. Its updates (1.6.x) are cumulative: install the newest one. Updates since the first 1.6 builds are listed under [Updates in 1.6](#updates-in-16).

### Updates in 1.6

**1.6.1.0**

- **AI Bot access setup: a user's own lines are exceptions over the roles.** *Enabled = Yes* adds the item for the user, *No* removes it, and with no line of their own the user gets what their roles give.
- **A security role can carry a model connection.** The user's own enabled connection wins; otherwise the enabled connection of the role with the lowest priority number; otherwise the AI Bot parameters. MCP credentials stay personal.
- **AI Bot chat as a full page**, with a tile in Workspaces.
- **Hide tool calls in chat** in My setup.
- The question before removing an access line names what is removed.

**1.6.0.10**

- **MCP servers can sign in with OAuth 2.1.** For a server that publishes its OAuth settings, such as Atlassian Rovo MCP, **Discover OAuth** on the MCP servers form reads them and registers the client. Each user then signs in once on **My MCP connections**, and the agent calls the server as that user. The tokens are stored encrypted per user and refreshed when they expire. Runs that nobody watches (batch, schedules, the External API) never use a user's sign-in.
- **MCP tool calls work with servers that require a session**: the client starts the session before the first tool call and no longer sends the agent's internal arguments to the server.
- **MCP keys of any length**: the key field is no longer cut at 260 characters (an Atlassian API token in Basic form is longer). The key is masked on the form, and a header prefix such as *Basic* is followed by a space.
- **MCP errors say what failed** (name resolution, TLS, connection refused) instead of "One or more errors occurred".
- **MCP servers form**: the tools grid shows only the tools of the selected server.

**1.6.0.6 – 1.6.0.9**

- **Web search**: the `web_search` tool searches the web through Brave Search or Tavily, with the provider and key set in AI Bot parameters, and returns results with their sources. `web_fetch` returns page text without runs of empty lines.

### Licence key (full edition)

- The full edition is activated with a licence key for your Microsoft Entra tenant, with a first and last day and a number of users. It is entered on **AI Bot parameters > License** and checked inside your environment with a signature; nothing is sent to RyvSoft.
- Without a valid key, RyvSoft AI's pages, menu items, batch jobs, flow triggers and the External API stop with a message that gives the tenant ID to send to RyvSoft. Standard F&O pages and jobs are not affected, and the AI Bot parameters stay open so the key can be entered.
- More users than licensed shows a warning on the License page and never stops anyone.

### Access rights through standard F&O security

**Tables.** The AI Bot's record, SQL and file export tools, AI workspace widgets and report drafts now check more than the table permission. For a standard table, the user also needs access to a menu item that works with the table, with the matching right to read, change, create or delete, as in the F&O client. Data entities are checked with their own data service rights. Through the record tools, only system administrators can change system tables.

**Fields.** Field rights are checked in SQL, `query_data`, exports, record changes (before the card and again at Confirm), AI workspace widgets and report drafts. A hidden field cannot be selected, filtered on or sorted by. A hidden field that belongs to a relation or key can still join tables, but its value cannot be shown or compared with anything else.

**Record level security and companies in SQL.** SQL from `run_query`, the export tools and AI Reporting is refused when it reads a table that an XDS security policy limits for the user; `query_data` reads such a table and applies the policy. Every per-company table in SQL is limited to the companies the user may select, as F&O decides it. Reports set to read "all user companies" use the same companies.

**The AI Bot's own data.** When an ordinary user asks the agent about RyvSoft AI's own data, they get only:

- their own chats, change cards, activity log, memories and AI Reporting runs;
- their own AI workspace pages and the pages shared with them.

Tables with keys and credentials are for system administrators only.

**X++ code tools.** `call_method` and `run_class_chain` need a right to a menu item that runs the class, so a user can call only code they could also start from the client. A class that no menu item runs, such as a service or a helper class, is for system administrators only. A table method needs every right to the table; a display method needs only read. The check is made before the card is shown.

**Buttons are menu items.** The buttons of RyvSoft AI's own controls are action menu items checked on the server, so security roles decide who may use them: **Confirm** in the AI Bot; create, change, delete and share in the AI workspace; start, save draft, activate and run in AI flows; **Publish**, **Unpublish** and **Create derived report** in AI Reporting.

### Security roles

Each tool has a clerk role and an administrator role, and two roles cover everything:

| Role | For |
|---|---|
| RyvSoft AI clerk | Everything a clerk does: chat with agents, build and use their own AI workspace pages, run AI reports, start the AI flows they have access to |
| RyvSoft AI administrator | Set up RyvSoft AI as a whole |
| AI Bot clerk / AI Bot administrator | Chat with agents / set up the AI Bot |
| AI workspace clerk / AI workspace administrator | Build and use their own workspace pages / also share pages |
| AI Reporting clerk / AI Reporting administrator | Run AI reports / also design, publish, export and import them |
| AI flow clerk / AI flow administrator | Start the flows they have access to and approve their steps / design, activate and follow every flow |
| AI Bot access administrator | Maintain AI Bot access setup (unchanged) |
| RyvSoft AI integration | The F&O user an external system signs in as (unchanged) |

Roles add up. Privileges sit only inside duties, so you can also build your own roles from the duties. Released roles and duties keep their AOT names, so existing assignments keep working, but some labels change: the duties *View the AI workspace*, *Maintain AI Reporting definitions* and *Run AI Reporting reports* are now **AI workspace clerk**, **AI Reporting administrator** and **AI Reporting clerk**; the roles *RyvSoft AI user* and *AI Reporting designer*, where you have them, are now **RyvSoft AI clerk** and **AI Reporting administrator**.

The AI workspace rights moved out of the AI Bot duties into the AI workspace duties. The **AI workspace clerk** duty (formerly *View the AI workspace*) now also builds the user's own pages, and sharing pages is in the **AI workspace administrator** duty.

### AI Reporting: rights when publishing and running

- **Publishing** needs the right to change reports. The publisher also needs rights to the tables, fields, range fields and SQL in the report's data set. Missing rights to the data are shown in the report's readiness list.
- **Running a published report** needs the right to run AI Reporting reports, but no longer the user's own rights to each table and field: the publisher's rights were checked at publishing. Record level security and the user's companies still limit SQL, as above. Drafts are still checked against the rights of the person who runs them.
- **Parameters:** in a published report, a parameter value can no longer be a condition. Lists, ranges and wildcards still work.

**Before you update:** there is no access list per report. Anyone with the right to run AI Reporting reports can run published reports, also when they have no rights to the data in them. Anyone who can open the run history can also see other people's runs and their files. Review the roles that give these rights, and do not publish confidential data until you have done so.

### AI Reporting

- **Export and import reports.** **Export reports** and **Import reports** on the Reports form move reports with their base reports, data sets, templates (current file) and the macros they use as one JSON file. The import checks the whole file, shows a preview and runs in one transaction. Publication state, destinations, runs and file version numbers are not carried: publish the reports again in the target environment.
- **File names with parameters.** The output file name can use `{{ParameterName}}` of a report parameter besides `{{ReportId}}` and `{{RunDate}}`, for example `EInvoice_{{InvoiceId}}.xml`. The readiness list warns about a marker that nothing can fill.
- **Faster runs.** Queries are built once per run and read only the fields they use, CSV and text output is streamed, and Excel styles are set per column.
- The **Runs** menu item and form are now called **AI Reporting runs**.

### AI Bot

- **The agent knows where you are.** It follows the form and record you have open, also after Back or closing a dialog, and the AI workspace page that is open. The selected record is passed on only when you may read its table.
- **Context on every step.** The session context (user, company, date, open form, memories) is sent with every step of a request, not only the first, so the agent keeps it through long tool loops.
- **Lower model cost.** Text that changes on every call is no longer part of the system prompt, so providers that cache prompts keep the tools, the system prompt and the history in their cache. In our measurements most of the input of a request (over 90%) was read from the cache.
- **Token use in the activity log.** A new event type, **Model call**, records the input, cache-read, cache-write and output tokens of every model call.
- **Clearer results.** Errors from the agent's own attempts no longer appear in your message bar; the agent still gets them. A bulk change that saved only some rows shows the counts and the reasons on its card. Long values on confirmation cards wrap, and wide tables scroll inside the card.
- **Tool fixes.** `delegate_to_agent` gives the sub-agent its own iteration budget; `run_class_chain` takes enum values by name and stops with the valid names when one is unknown; date-time fields can be written by the record tools; a `create_record` preview no longer uses up a number from a continuous number sequence. **Confirm all** saves the chat history once for all cards.
- **Initialize Knowledge** no longer describes RyvSoft AI's own objects, which made the system prompt longer without helping.
- Faster chat: lighter reads per step, and the chat stops polling while its browser tab is hidden.

### AI workspace

- **Realtime AI blocks run.** A block in Realtime mode now runs the agent when the page opens, on Refresh or at the block's interval (at least 60 seconds), with the viewer's rights in the block's company. On a shared page it may use only a short list of read tools: no web access, MCP tools, other agents or changes.
- A loading card shows while a page, a form or a change is loading.
- Numbers are formatted in the F&O user's language, not the browser's.
- A page in edit mode can be left for another page.
- Faster pages: rows are paged by position, the page list needs fewer queries, and replies carry only new results.

### AI flows (new)

Automation inside F&O in the style of Power Automate. A flow reacts to a trigger, reads and changes F&O data, asks people for approval, calls services and AI, and keeps a history of every run. **Navigation:** RyvSoft AI > Workspaces > AI flows, with the tiles **Waiting for my approval** and **Failed flow runs**.

- **Triggers:** Start manually, On a schedule (standard recurrence), Business event (standard F&O business events), Record changed (any table; one run per change, or collected into one run), Sales invoice posted, Called by a flow. A trigger can have a start condition and a limit on runs at the same time.
- **Blocks:**

  | Group | Blocks |
  |---|---|
  | F&O data | Read data, Create record, Update record, Delete record |
  | F&O operations | Run F&O operation, Run report (PDF, Excel, Word, CSV) |
  | Logic | Condition, Switch, For each, Repeat until, Try, ttsbegin, ttscommit, ttsabort, Set variable, Increment variable, Append to variable, Parse JSON, Wait |
  | Data operations | Compose, Select, Filter array, Join, Create CSV table, Create HTML table, Parse XML, Select in XML |
  | Files | Create file, Attach file to record |
  | People | Ask for approval |
  | Output | Send e-mail (with attachments), Notify, HTTP request |
  | AI | AI block |
  | Flow | Call flow, End, Terminate |

- **Transactions:** **ttsbegin**, **ttscommit** and **ttsabort** save the changes of several blocks together, or none of them, as in X++. They can be nested; an error rolls back everything up to the outermost ttsbegin. Every path is checked before a flow can be activated.
- **Changes:** each flow has a change mode: *Approval* (default; every change waits for a person), *Direct* or *Read only*. A flow runs as its run-as user and can only see and change what that user may.
- **Who starts a flow:** an access list per flow (users or security roles). People on it start the flow in **Start flows and see runs**, and the flow runs as them.
- **Run history:** every run with its steps, outputs and messages; **Retry** and **Resubmit** for people who can change flows. Outputs of a block can be hidden from the history.
- **Design:** a drag-and-drop designer with checks, values from earlier blocks and formulas. In the AI Bot, the agent can read, check and test-run flows (a test run changes nothing), propose a draft that a person activates, and start flows.
- **Dispatcher:** activating a flow schedules the dispatcher batch job, which starts runs from events and schedules. The Record changed trigger with the database log reads only the companies of the flow, through the standard index, and works across companies.
- **Clean-up:** **Periodic tasks > Clean up > Clean up AI flow runs** deletes finished runs.

### Fixes

- Users without administrator rights can open the AI Bot from the settings menu.
- **Maintain AI workspace** and **Share AI workspace pages** now give their create and delete rights after a security synchronization.
- When another session is opened while the chat is open, the chat shows the chosen session.

### Upgrade steps

1. Run a database synchronization (new tables for AI flows, new fields and indexes).
2. **Review the roles of your RyvSoft AI users.** Assign the new clerk and administrator roles, or add their duties to your own roles:
   - users who build AI workspace pages need the **AI workspace clerk** duty, and users who share pages the **AI workspace administrator** duty; the AI Bot duties no longer give these rights;
   - roles that had *View the AI workspace* can now build their own pages;
   - roles that you built from single privileges need the privilege **Confirm AI Bot changes** for the Confirm button.
3. A table that a role reaches only through a service, a batch job or a data entity may now be refused as a table. The role then needs a menu item that works with that table.
4. Check the agents that use `call_method` or `run_class_chain`: a class that no menu item runs now works only for system administrators.
5. Review the AI Reporting reports that are already published, because their publishers were not checked. Then publish again the ones you want to keep.
6. Review who can run AI Reporting reports and open the run history.
7. Test the most important agents, widgets and reports as an ordinary user, not as a system administrator.

### Known limits

- XDS security policies of roles that a user gets only through a Microsoft Entra security group are not considered in SQL.
- SQL checks the rights to the tables and views the query names. For an ordinary database view, the rights to the view and its fields are checked, not the rights to the tables behind it.
- If a table is only joined on a form, the form's menu item can still count as access to the whole table.
- There is no access list per AI Reporting report, and anyone with the run history right sees other people's runs and their files.
- Semantic knowledge search needs an embedding endpoint. Without one, the knowledge base is searched by keywords.

## 1.5.0.3 (November 2026)

### AI Bot access by security role

You no longer need a setup row for every user. Give tools, agents, tables and knowledge base documents to a **security role** once, and every user who holds the role gets them. New employees get access as soon as they get the role, and a user who changes jobs gets the access of their new role.

**Navigation:** RyvSoft AI > Setup > AI Bot access setup (formerly *User setup*)

- **One list, two kinds of rows:** **User** rows (as before) and **Role** rows. Use **Show: All / Users / Roles** to filter.
- **New** opens a short dialog: choose the **Setup type**, then the user or the security role. The role lookup lists only roles that have no access setup yet.
- **Both kinds have the same tabs:** Tools, Agents, Tables, Knowledge, with **Set as default** on the Agents tab. Connection and Memory stay on User rows only: a model connection or an MCP credential belongs to one person and is never shared through a role.
- **Effective access** tab on a User row: the tools, agents, tables and documents the user really gets, which row each one comes from, and in which companies.
- **Users with this role** tab on a Role row: who holds the role and for which companies.
- **Tables** tab: the table allow-list now has its own tab, for users and for roles.

**How a user's access is decided**

| User's own row | Result |
|---|---|
| Exists, **Use role access** = No | The user's own lists decide, exactly as in 1.4. Every existing row works this way after the upgrade |
| Exists, **Use role access** = Yes, or no own row | The Role rows of all roles the user holds are combined |

**A user row and Role rows are never mixed.** Access always comes from one place, so you can always tell where it came from:

- A user with their own row and **Use role access** = No gets only that row's lists, even if they also hold roles that have Role rows. Their roles add nothing.
- With **Use role access** = Yes the roles decide; the user's row adds no tools, agents, tables or documents. It keeps only the user's personal settings: model connection, MCP credentials, memories and default agent.
- **Enabled** = No on the user's own row blocks that user in both cases, even when their roles would give access. Use it to stop one person without changing their roles.
- To give one user a little more than their role, create a role for the extra access, set up a Role row for it and assign that role to the user.

When roles are combined:

- **Tools and agents:** the union of what the roles list. A role that lists no tools or agents gives none, so an empty role never opens everything.
- **Companies:** an agent that comes from a role assigned for some companies only (a role assignment with organizations) works only in those companies. In other companies it is not offered, and a direct request is refused.
- **Tables and knowledge:** if any of the user's roles has no list, the user is not restricted; otherwise the union of the lists applies.
- **Default agent:** the user's own choice in My setup while it is still allowed; otherwise the default of the role with the lowest **Priority** number.
- The agent's own tool list and every F&O security check still apply. A Role row never gives a right the user does not have in F&O.
- Role assignments that are disabled or outside their valid dates are ignored. A change to a user's roles takes effect within 5 minutes; a change in AI Bot access setup takes effect immediately.

**Who may set up roles:** a system administrator may set up any role. Anyone else with access to the form may set up only the roles they hold themselves; on other roles' rows the line buttons are disabled.

**New security role:** **AI Bot access administrator** maintains AI Bot access setup, without the rest of the AI Bot administration.

**Activity log:** a refused request is logged with the reason, for example *no access setup for the user or any of their roles* or *agent X is not allowed in company Y*.

### Agent library: export and import as JSON

Move agents and skills between environments as one file, with full instruction texts of any length. Data management (DMF) text imports cut a text field at 32,768 characters, so a long agent instruction could arrive cut off; the library file has no such limit. The DMF entities are still there and work as before.

**Navigation:** RyvSoft AI > Periodic tasks > Agent library > **Export library** / **Import library**, or the **Library** tab on the Agents and Skills forms.

- **Export library** writes all shared agents (with their tools and skill links) and all skills (with their required tools) to one UTF-8 JSON file. Run in batch, the file is attached to the batch job.
- **Import library** checks the whole file before it writes anything. It creates what is missing and updates what exists, by agent ID and skill ID, in one transaction. It never deletes, and it skips rows that have not changed.
- **Preview only** shows what the import would change, without writing anything. Run it first.
- **Rights:** export is in the agent and skill View and Maintain privileges, import only in Maintain.

### Initialize Knowledge runs in batch

**Initialize Knowledge** (the AI writes the environment knowledge from your metadata) can take several minutes. It is now a batch job and runs in batch by default, so nobody has to keep a session open. It is also under RyvSoft AI > Periodic tasks.

### Standard F&O reports from the agent

The agent can now run standard F&O (SSRS) reports and attach the result to the chat as PDF, Excel, Word or CSV, for example *"send me the customer aging report for USMF as Excel"*. It works in the chat and in batch runs.

- The report runs with the user's own rights: the user needs access to the report's menu item, and F&O security applies as for a report started from the menu.
- The agent fills the report's parameters and ranges by name. If a parameter is unknown or the report refuses to run, the agent gets the reason and can correct the request.
- There is no new tool to grant: reports go through the existing file export tool (`start_export`).

### AI workspace

**Share pages.** A page owner can share a page with users, security roles or everyone, from the new **Access** panel. Viewers find it in their launcher read-only and see only the data their own rights allow. A viewer can **make a copy** to change it. Sharing needs the new privilege **Share AI workspace pages**.

**Buttons.** A new Button widget can:

- open a form or report with the record selected in another widget, also in another company;
- ask the agent in a new chat, with fields of the selected record filled into the question;
- export a widget to CSV (all rows, not only the visible page);
- go to another page, open a web link, or refresh the page.

**New widgets:**

- **Trend** by day, week, month, quarter or year; periods with no data show as zero.
- **Pie / donut.**
- **Pivot** with heat map and totals.
- **Record card** with totals from related data.
- **KPI** gains a period, the change against the previous period, a sparkline and a target.

**Click to filter.** Clicking a bar, a slice or a pivot cell now filters the linked widgets by that value.

**Fixes:**

- F&O table rights are checked for every table a widget reads, and record level security always applies.
- A KPI counts all rows; grouping without a measure counts rows.
- With nothing selected in the driving widget, a linked widget shows a message instead of filtering on a blank value.
- Saving a widget with joined data sources no longer overwrites a joined source.
- Removed delivered templates are disabled instead of deleting the widgets users built from them.

### AI Reporting: published reports keep their macros

Publishing a report now freezes the formula macros it uses, including macros called by other macros, into the published version. Editing, disabling, or deleting a macro no longer changes the output of reports that are already published; Preview still uses the current macros, and the report shows that it has unpublished changes until it is published again. Reports that were published before this update and use macros show unpublished changes until they are published again, because their published version does not yet include the macros. The help for the output file name now lists only the supported placeholders ({{ReportId}} and {{RunDate}}), and the unsupported file type message now includes CSV and Text.

### AI Reporting and AI workspace agents rebuilt as core plus skills

The AI Reporting assistants and the AI workspace designer now keep a short core instruction and load the details only when needed: 12 reporting skills (datasets, SQL sources, formulas, variables and macros, Excel, XML/JSON and CSV/TXT templates, mappings, publish and derive, run and debug, e-invoice XML) and 9 workspace skills. Their instructions were checked against the product and corrected. Answers are more precise, and each request uses fewer tokens. Get them by importing the agent library file.

### Upgrade steps

1. Run a database synchronization (new fields and a new unique index on the access setup table, and a new table for shared workspace pages).
2. To share workspace pages, give the privilege **Share AI workspace pages** to the roles that should share.
3. To get the rebuilt AI Reporting and AI workspace agents, import the 1.5 agent library file (delivered with the subscription) with **Import library**, with **Preview only** first.
4. Publish again the AI Reporting reports that use macros, so that their published version includes the macros.
5. Existing user rows keep their own lists, so AI Bot access does not change until you add Role rows or switch a user's **Use role access** to Yes.
6. To move a team to role-based access: create a Role row for their role, fill its Tools and Agents tabs, check the **Effective access** tab of one user, then set **Use role access** = Yes on the users' own rows (or delete those rows).

## 1.4.0.1 (November 2026)

### Agent activity log: who did what

Every session is now logged: you can see who asked the agent what, what it did, and what changed. This covers chats, scheduled runs, External API calls and the AI workspace.

**Navigation:** RyvSoft AI > Setup > Agent activity log

- **One row per event:**
  - each request;
  - each tool call, with its duration and the tables it used;
  - each tool the agent was not allowed to use, with the reason;
  - each change it proposed, and what happened to it: confirmed, cancelled, rejected, failed or expired.
- **Columns:** user, session title and ID, agent, calling agent (for sub-agents), schedule, source, company, event type, tool, tables, summary, records and duration. Each change row shows what changed, for example `CustGroup = 30, Name = Wholesale`.
- **Filters:** date range, user, agent, event type, source, company, and **Changes only**.
- **Open session** shows the whole session in order, read-only, with a header: title, user, agent, source, schedule and start time.
- **Open record** opens the changed record in its own F&O form, in its company. It follows the admin's own menu item security.
- The log is for administrators only: it is in the **AI Bot administrator** duty. Users still see only their own chat sessions.

**Settings:** AI Bot parameters > Activity log

| Field | Default | Description |
|-------|---------|-------------|
| Log agent activity | Yes | Record a row for every request, tool call, denial and change made through the agent |
| Store request text | Yes | Store the user's message text in the log. Tell your employees that their requests to the agent are logged |
| Retention (days) | 365 | How long the log is kept. 0 = keep it for ever |

Business data is not copied into the log. A change row identifies the record and the changed fields; for a deleted record, only its key is kept.

### Knowledge base access per user

- **User setup** has a new **Knowledge** tab. It works like the Agents tab: **Initialize documents**, **Add document**, **Remove document**, **Enable** and **Disable** for the marked rows.
- **Empty list:** the user can use every document, as before.
- **List with rows:** the user can use only the enabled documents. A document added later must be added to the list.
- The filter applies to the automatic context and to the `search_knowledge` tool, in the chat, scheduled runs, the External API and sub-agents.
- Clerks no longer open the **Knowledge base** form; they use the knowledge base through the agent. The form stays for administrators.
- Deleting a document also deletes its access rows.

### New batch job: Activity log clean-up

**Navigation:** RyvSoft AI > Periodic tasks > Clean up agent activity log

- Deletes log rows older than the retention period.
- Leave **Retention (days)** in the dialog at 0 to use the value from AI Bot parameters. Then you schedule the job once and change the retention in the parameters only.
- When the retention in AI Bot parameters is 0 too, nothing is deleted.

### Upgrade steps

1. **Switch the log on.** After the upgrade, an existing environment has the log off: Log agent activity = No, Store request text = No, Retention = 0. Either:
   - open **AI Bot parameters > Activity log** and set Yes / Yes / 365 days; or
   - run **Initialize AI Bot user setup**. It sets Yes / Yes / 365 when all three are still unset, and leaves the row alone when an administrator has changed any of them.
2. **Schedule the clean-up.** On each environment, schedule **Clean up agent activity log** as a recurring batch job, for example daily. The existing **AI Bot session cleanup** job no longer cleans the activity log.
3. **Knowledge access:** nothing to do. Existing users have no rows on the Knowledge tab, so they keep every document until an administrator fills their list.
