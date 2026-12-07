# Kanban and Notion setup (portable template)

A fill-in-the-blanks guide for standing up the same two-board Kanban, Drive logs, Notion mirror, and daily reports in a fresh Grok Bot.

Replace every `<PLACEHOLDER>` before you use a prompt or create a database. A worked example with sample filled values is in the appendix. Replace every placeholder with your own IDs. Do not copy another crew's IDs into a new workspace.

This document describes a system that was verified from live Notion schemas, box log files, sync scripts, bot profiles, and transcripts. Anything that could not be verified is marked **Unverified**.

No secrets or API tokens belong in this file or in any card.

---

## How to use this file

1. Fill the placeholder table in section 0.
2. Create the Drive files, Grok Bot canvas (optional), and Notion databases using section 2 and the checklist in section 5.
3. Paste the board-owner bot instructions and routine prompts from section 4 into the new bot, then swap in your filled values.
4. Keep the source of truth on the box CSVs and Drive CSVs. Notion is a mirror only. Never push Notion edits back into the CSVs.

---

## 0. Fill-in-the-blanks

Copy this table and fill it in for the new crew.

| Placeholder | Meaning | Example shape |
|---|---|---|
| `<OWNER>` | The human who owns the work and gives the only yes for send, post, deploy, spend, merge, or install | First and last name |
| `<TIMEZONE>` | IANA timezone for all schedules and stamps | `Africa/Nairobi` |
| `<TZ_ABBREV>` | Short label used in reports | `EAT` |
| `<ORCHESTRATOR_BOT>` | Routes work, writes the end-of-day report, runs the morning reminder | Boss bot name |
| `<BOARD_OWNER_BOT>` | Owns the Task Log, Bot Work Log, Kanban canvas, and Notion mirror | Planner bot name |
| `<DEV_BOT>` | Software bot that must show Coding board cards after every step | Dev bot name |
| `<CREW_BOTS>` | Select options for Agent: crew bots, plus coding tools and `<OWNER>` | Comma-separated names |
| `<MACHINES>` | Select options for Machine | e.g. Box, MacBook, Linux laptop, Cloud |
| `<CODING_PROJECTS>` | Select options for the Coding board Project field | Product names |
| `<NONCODING_AREAS>` | Select options for the Non-coding board Area field | Lane names |
| `<PARENT_PAGE_TITLE>` | Notion parent page that holds both boards and Daily Reports | e.g. Crew Kanban |
| `<PARENT_PAGE_ID>` | Notion ID of that page | 32-hex id |
| `<CODING_DB_ID>` | Notion database ID for the Coding board | 32-hex id |
| `<CODING_DS>` | Coding board data source | `collection://...` |
| `<NONCODING_DB_ID>` | Notion database ID for the Non-coding board | 32-hex id |
| `<NONCODING_DS>` | Non-coding board data source | `collection://...` |
| `<DAILY_REPORTS_DB_ID>` | Notion database ID for Daily Reports | 32-hex id |
| `<DAILY_REPORTS_DS>` | Daily Reports data source | `collection://...` |
| `<DRIVE_LOGS_FOLDER>` | Drive folder that holds the live CSVs | Folder name and id |
| `<TASK_LOG_CSV_ID>` | Drive file id for `Task Log.csv` | id |
| `<BOT_WORK_LOG_CSV_ID>` | Drive file id for `Bot Work Log.csv` | id |
| `<LOGS_DIR>` | Box path for the master CSVs and scripts | e.g. `/workspace/logs` |
| `<CREW_LOG_DIR>` | Box path for the nightly capture feed | e.g. `/workspace/crew-log` |
| `<KANBAN_CANVAS_URL>` | Optional Grok Bot Page that renders the Task Log | canvas URL |
| `<MORNING_REMINDER>` | Daily open-task reminder | default `8:00` `<TZ_ABBREV>` daily, including weekends |
| `<EOD_START>` | When the end-of-day report routine starts | default `19:45` `<TZ_ABBREV>` daily |
| `<EOD_DUE>` | When the end-of-day report should be in chat | default `20:00` `<TZ_ABBREV>` |
| `<NIGHTLY_CAPTURE>` | Link and open-task capture, plus dashboard refresh | default `21:00` `<TZ_ABBREV>` daily |
| `<WORK_CHECK>` | Orchestrator work check (hand off unfinished work that does not need `<OWNER>`) | default `9:00` `<TZ_ABBREV>` daily, including weekends |
| `<BOARD_SWEEP>` | Board-owner quiet-task sweep | default `9:00` and `15:00` `<TZ_ABBREV>` |

---

## 1. Overview and tiers

The system has three layers that show the same work, plus a capture feed that is not a second tracker.

```text
  <OWNER> and crew bots
           |
           v
  +------------------+     after every change      +---------------------------+
  | Source of truth  | --------------------------> | Notion mirror             |
  | <LOGS_DIR>/      |  plan, MCP write, commit    | Parent: <PARENT_PAGE_TITLE>     |
  |   tasks.csv      |                             |  - Coding board           |
  |   bots.csv       |                             |  - Non-coding board       |
  | Drive CSVs       |                             |  - Daily Reports (1/day)  |
  | Optional canvas  |                             +---------------------------+
  +------------------+
           ^
           | nightly pull (status still lives in tasks.csv)
           |
  +------------------+
  | Capture feed     |
  | <CREW_LOG_DIR>/  |
  |  tasks.jsonl     |
  |  links.jsonl     |
  |  OPEN-LOOPS.md   |
  +------------------+
```

**Pull, never push.** No bot approves its own work. `<OWNER>`'s gates (merge, push, deploy, spend, install, database change, send, post, submit, pay, register) always need `<OWNER>`'s own yes. Another bot's say-so is not that yes.

### 1.1 Two boards

| Board | What goes on it | Notion status columns (left to right) |
|---|---|---|
| Coding board | Software projects (see routing in section 3) | Backlog, Ready, Building, Codex review, `<OWNER>` tries it, `<OWNER>`'s yes to ship, Done, Parked |
| Non-coding board | Jobs, content, business, admin, events, crew process | Inbox, Next, Doing, Waiting on others, `<OWNER>`'s yes or input, Done, Parked |

Blocked is a checkbox flag on both boards, not a column.

There is also a "Who's working where" view on each board: open cards that have an Agent or a Machine, grouped by Machine, then by Agent.

An optional Grok Bot canvas can show the Task Log statuses directly (not the Notion workflow columns). Those Task Log statuses are the source vocabulary.

### 1.2 Status tiers (source of truth)

`tasks.csv` / the Drive Task Log uses these statuses. Open means not Done and not Deferred.

| Status | Meaning | Closed? |
|---|---|---|
| Backlog | Logged, not ready to pull | No |
| To do | Ready to start | No |
| In progress | Someone is working it | No |
| Waiting on `<OWNER>` | Needs a decision, review, or yes | No |
| Waiting on others | Waiting on someone who is not `<OWNER>` | No |
| Blocked | Cannot move; also set the Blocked flag on Notion | No |
| Unknown - check | Status is unclear; confirm before inventing progress | No |
| Deferred | Parked, with a revisit condition | Yes (not counted as open) |
| Done | Finished, with cited proof | Yes |

These map onto Notion columns as in section 3. If a card is already on an allowed finer-grained Notion status (for example Building vs Codex review), that finer status is kept.

### 1.3 Work-in-progress caps

Bots police these caps. Notion does not enforce them. Imported history may already sit over the caps; that is expected.

**Coding board**

| Column | Cap |
|---|---|
| Ready | 5 |
| Building | 3 |
| Codex review | 3 |
| `<OWNER>` tries it | 3 |
| `<OWNER>`'s yes to ship | 4 |

**Non-coding board**

| Column | Cap |
|---|---|
| Next | 7 |
| Doing | 3 |
| `<OWNER>`'s yes or input | 7 |

Every Non-coding card in Waiting on others should have a Chase date. If the Task Log has none, leave the date blank rather than inventing one.

### 1.4 Priority tiers for requirements (not a board column)

This is a standing work rule, not a Notion or Task Log property. Keep every requirement on one of these lists, with a revisit condition on Deferred items. A tight budget is a reason to sequence work, not to quietly drop a requirement.

| Tier | Use |
|---|---|
| P0 | Must be in the current slice of work |
| P1 | Needed soon, after the P0 list |
| Deferred | Not now. Write the condition that brings it back |

### 1.5 Stall classes

When work stalls, classify it before retrying. Write the class in the Task Log `blocker` text, and in the capture-feed blocker object when you use `<CREW_LOG_DIR>`.

| Class | Meaning |
|---|---|
| Access | Missing login, machine, or permission |
| Decision | A choice has not been made |
| Dependency | Waiting on other work |
| Owner | The owning bot is unclear or silent |
| Execution | The work itself is failing |
| Effort limit | Time, tokens, or credits ran out |
| Approval | Needs `<OWNER>`'s yes |
| Unknown | Not yet classified |

### 1.6 Card budget and ownership

- One owner per task at a time.
- Cap each card at 3 handoffs and 15 messages. If that budget runs out, mark the card blocked with the reason and stop.
- Silence means wait. Do not invent `decided_by`.
- Specialists do not spawn peer bots. They route through `<ORCHESTRATOR_BOT>`.
- Do not add a new bot to fix token burn or fan-out. Fix the handoff rules instead.

### 1.7 Fields every card should show

Each card shows who is working on it or last touched it (crew bots, Claude Code, Codex, or other tools) and which machine the work ran on.

Core fields (both boards): Name, Source id, Status, Agent, Owner (Bot), Touched by, Machine, Run status, Blocked, Blocker, Next step, Last active, Due date, Job id/PID, Model, Output, Log area, Log status.

Coding also has Project. Non-coding also has Area and Chase date.

---

## 2. Notion schema

Create one parent page titled exactly `<PARENT_PAGE_TITLE>`. Under it, create three databases with the titles exactly `Coding board`, `Non-coding board`, and `Daily Reports`.

On the parent page, state: two live boards; cards show which agent last worked on them, on which machine, and the run status; WIP caps are policed by bots; the Drive Task Log and optional canvas stay the source for import; Agent is the Task Log owner when it names one bot; Run status stays Unknown until an agent writes a start or finish line.

### 2.1 Coding board properties

Data source description (paste as the database description):

> Coding projects. WIP caps (bots police, Notion does not enforce): Ready 5, Building 3, Codex review 3, `<OWNER>` tries it 3, `<OWNER>`'s yes to ship 4. Blocked is a checkbox flag.

| Property | Type | Options / notes |
|---|---|---|
| Name | title | Card title, from Task Log title |
| Source id | text | Task id, e.g. `SID-48` |
| Status | status (default Backlog) | See groups below |
| Project | select | `<CODING_PROJECTS>` |
| Agent | select | `<CREW_BOTS>` (include Claude Code, Codex, Cursor, and `<OWNER>` if you use them) |
| Owner (Bot) | text | Raw Task Log owner, even when it is a compound name |
| Touched by | text | Owner plus latest non-board-owner Bot Work Log line for this id |
| Machine | select | `<MACHINES>` |
| Run status | select | Running (green), Finished (blue), Failed (red), Idle (gray), Unknown (default) |
| Blocked | checkbox | Set when status is Blocked, or when an open non-"Waiting on `<OWNER>`" row has blocker text |
| Blocker | text | Free text, include a stall class when known |
| Next step | text | From Task Log |
| Last active | date | Task Log updated date |
| Due date | date | Never invent |
| Job id/PID | text | Never invent |
| Model | text | Never invent |
| Output | url | Never invent |
| Log area | text | `area > project` from the Task Log |
| Log status | text | The Task Log status word, so the board mapping does not hide it |

**Status groups and colors** (verified on a live board)

| Group | Option | Color |
|---|---|---|
| To do | Backlog (default) | gray |
| To do | Ready | blue |
| In progress | Building | yellow |
| In progress | Codex review | purple |
| In progress | `<OWNER>` tries it | orange |
| In progress | `<OWNER>`'s yes to ship | red |
| Complete | Done | green |
| Complete | Parked | brown |

**Suggested Agent colors:** the dev bot blue; Claude Code orange; Codex green; Cursor purple; `<OWNER>` gray; other crew bots default unless you choose colors.

**Suggested Machine colors:** Box blue; primary laptop gray; second laptop brown; Cloud purple.

**Views**

1. Default view: table, all properties visible.
2. Board (icon clipboard): board, compact cards, group by Status ascending, sub-group by Project. Show Name, Agent, Machine, Run status, Blocked, Due date.
3. Who's working where (icon desktop): board, compact cards, group by Machine, sub-group by Agent (hide empty sub-groups). Filter: Status is not Done, Status is not Parked, and (Agent is not empty OR Machine is not empty). Show Name, Status, Run status, Last active, Job id/PID, Blocked.

### 2.2 Non-coding board properties

Data source description:

> Jobs, content, business, property and admin, events. WIP caps (bots police, Notion does not enforce): Next 7, Doing 3, `<OWNER>`'s yes or input 7. Every Waiting on others card needs a chase date. Blocked is a checkbox flag.

Same properties as the Coding board, except:

| Difference | Detail |
|---|---|
| No Project property | Use Area instead |
| Area | select: `<NONCODING_AREAS>` (typical: Jobs, Content/social, business, Property/admin, Events, Other) |
| Chase date | date, required in spirit for Waiting on others, never invented |
| Status default | Inbox |

**Status groups and colors**

| Group | Option | Color |
|---|---|---|
| To do | Inbox (default) | gray |
| To do | Next | blue |
| In progress | Doing | yellow |
| In progress | Waiting on others | purple |
| In progress | `<OWNER>`'s yes or input | red |
| Complete | Done | green |
| Complete | Parked | brown |

**Views:** same three as the Coding board, but the Board view sub-groups by Area instead of Project.

### 2.3 Daily Reports database

Title must stay exactly `Daily Reports`. Description:

> One page per day for the morning crew summary and the `<EOD_START>` end-of-day Kanban report. Day page titles use the exact form `Fri 4 Dec 2026` (short weekday, day with no leading zero, short month, year). Source of truth is the Drive Task Log and `<LOGS_DIR>/tasks.csv`. Do not use this database as a second task tracker.

Do not edit the Coding or Non-coding databases when writing Daily Reports.

| Property | Type | Meaning |
|---|---|---|
| Name | title | Day page title, e.g. `Fri 4 Dec 2026` |
| Date | date | The report date |
| Done count | number | Status is Done and the updated date is the report date |
| In progress count | number | All rows with status In progress |
| Waiting on `<OWNER>` count | number | All rows with that status (name the property to match) |
| Blocked count | number | All rows with status Blocked |
| New count | number | Started date is the report date |

Open total (shown in the top callout, not a property) means status is not Done and not Deferred.

View: default table showing all properties.

### 2.4 Daily report page template

Create today's page as the first template. Icon: calendar. Full width is fine. Body, in this order:

```markdown
<callout icon="☀️" color="blue_bg">
<DAY_TITLE> morning: <OPEN> open, <DONE_TODAY> done today, <WAITING> waiting on <OWNER>, <BLOCKED> blocked. <IN_PROGRESS> in progress, <NEW> new today. <TOTAL> tasks in the Task Log.
</callout>

Source of truth: [Drive Task Log](<TASK_LOG_URL>) and [Kanban canvas](<KANBAN_CANVAS_URL>).

Counts computed from <LOGS_DIR>/tasks.csv (<TOTAL> tasks) as of <STAMP> <TZ_ABBREV>. Open means status is not Done and not Deferred. Done today means status is Done and the updated date is <YYYY-MM-DD>. New today means the started date is <YYYY-MM-DD>. Task IDs link to Notion Kanban cards where a match exists in notion-map.json.

## Morning summary

From the crew-log sync on this date (bots.csv), plus the Task Log.

- **<BOT>** - <task>: <outcome> Open: <next>

## 🟢 Done today (<N>)

<one line or toggle per task, with Source id linked to the Notion card when mapped>

## 🔵 In progress (<N>)

...

## 🟡 Waiting on <OWNER> (<N>)

All open Waiting on <OWNER> rows, grouped by area. Long next steps are inside Details toggles.

...

## 🔴 Blocked (<N>)

...

## 🆕 New today (<N>)

...

<toggle>
Yesterday (<YESTERDAY_TITLE>) closed (<N>)

...
</toggle>

## End-of-day Kanban report

<callout icon="🌙" color="gray_bg">
Placeholder. <ORCHESTRATOR_BOT>'s <EOD_START> routine fills this section. Do not edit the Morning summary or the status sections above.
</callout>

<toggle>
Filled at <EOD_START>

Empty until the end-of-day routine runs.
</toggle>
```

Rules the evening routine depends on:

- The end-of-day heading must stay exactly `## End-of-day Kanban report`.
- The placeholder toggle title is `Filled at <EOD_START>`.
- The evening routine fills only that section. It must not edit the Morning summary or the status sections above it.
- After the evening run, append (do not replace the heading) a night callout and the same five groups: New today, Done today, In progress, Waiting on `<OWNER>`, Blocked or open risk, with matching emoji (sparkles, green, blue, yellow, red). Put long extras in toggles. Counts in the night callout are item counts from that day's sources, not necessarily the full Task Log totals. Say so in the callout.

---

## 3. How sync works

### 3.1 Who writes, and when

| Store | Who writes | When | Direction |
|---|---|---|---|
| `<LOGS_DIR>/tasks.csv` and `bots.csv` | `<BOARD_OWNER_BOT>` | After every task add, move, or close, and after each bot report | Source of truth |
| Drive `Task Log.csv` and `Bot Work Log.csv` | `<BOARD_OWNER_BOT>` | Same moment, whole-file refresh | Mirror of the box CSVs |
| Optional Kanban canvas | `<BOARD_OWNER_BOT>` | Same moment (patch or rebuild from the CSVs) | Mirror of the box CSVs |
| Notion Coding and Non-coding boards | `<BOARD_OWNER_BOT>` | Same moment, after the Drive and canvas refresh | Mirror of `tasks.csv` only. Never push back |
| Daily Reports, morning half | `<BOARD_OWNER_BOT>` | Each morning, new page (or refresh today's page) | Built from `tasks.csv` and `bots.csv` |
| Daily Reports, `## End-of-day Kanban report` | `<ORCHESTRATOR_BOT>` | `<EOD_START>` routine | Appends to today's page only |
| `<CREW_LOG_DIR>` | `<ORCHESTRATOR_BOT>` (nightly capture) | `<NIGHTLY_CAPTURE>` | Capture feed. `<BOARD_OWNER_BOT>` pulls it into the masters, and never treats it as a second tracker |

Nothing is deleted or archived on Notion without `<OWNER>`'s yes. Closed work sits in Done or Parked.

The box has no Notion API token in the reference setup. `notion_sync.py` only computes what to write. Writes go through the user-Notion connector.

### 3.2 After-every-change sequence

1. Back up the CSVs, edit `tasks.csv` and/or `bots.csv`, run `python3 build_logs.py`.
2. Refresh the Drive CSVs with a whole-file update (`Task Log.csv` from `tasks.csv`, `Bot Work Log.csv` from `bots.csv`).
3. Patch or rebuild the Kanban canvas.
4. `cd <LOGS_DIR> && python3 notion_sync.py plan` (prints creates and updates; unchanged cards are skipped).
5. Apply the plan with the Notion connector: one `notion-update-page` per changed card, and `notion-create-pages` (up to 100 per call) for new cards, parented on `<CODING_DS>` or `<NONCODING_DS>`.
6. Add returned page ids and URLs to `notion-map.json`. Prefer create/update responses over SQL queries (the shared query quota can run out).
7. `python3 notion_sync.py commit` (add `--except ID,ID` for any failed card so the next plan retries them).
8. If the map gained cards, rebuild today's Daily Reports body and replace only that page's content, keeping `## End-of-day Kanban report` last.
9. Add a Bot Work Log line for the change: date, bot, task, status, next step.

Quick single-card path: `python3 notion_sync.py card <ID>` prints the properties and page id, then update that page.

### 3.3 Routing (task to board)

An existing card never changes board. `<OWNER>` can move a card by hand.

Coding if Task Log `area` is in your coding product areas plus `Side projects` and `Infrastructure & tools`, except:

- Named non-code projects stay on Non-coding even if the area is Side projects or Infrastructure. List those exception project names for the new crew (for example creative experiments, hackathons, and business-idea tickets).
- Launch or tester-signup tasks for a product can go to Non-coding even when the product itself is a coding area. Add any title rules you need, such as "title contains tester".

Everything else goes to Non-coding, including Bots & crew, Learning, Job search, Social & content, business, Personal admin, and Community.

**Coding Project select mapping (reference, adapt to `<CODING_PROJECTS>`):** map each Task Log area or project name to one option in `<CODING_PROJECTS>`. For example, Product A area to Product A; a poster or marketing app to Marketing site; Infrastructure & tools, and a named infra side project, to Infra; another named side project to that product option; other to Other.

**Non-coding Area select mapping (reference, adapt to `<NONCODING_AREAS>`):** Job search or Jobs to Jobs; Social & content to Content/social, except project Events to Events; business area to Business; Personal admin & finance to Property/admin; creative or showcase side projects to Content/social; Business ideas to Business; else Other.

### 3.4 Status mapping

If a card's current Notion status is already in the allowed set for its CSV status, keep it.

| Task Log status | Coding board | Non-coding board |
|---|---|---|
| Done | Done | Done |
| Deferred | Parked | Parked |
| Backlog | Backlog | Inbox |
| To do | Ready | Next |
| In progress | Building (allowed: Codex review) | Doing |
| Waiting on `<OWNER>` | `<OWNER>`'s yes to ship (allowed: `<OWNER>` tries it) | `<OWNER>`'s yes or input |
| Waiting on others | Backlog | Waiting on others |
| Blocked | Backlog + Blocked flag | Next + Blocked flag |
| Unknown - check | Backlog | Inbox |

### 3.5 Field mapping

- Name = title; Source id = id; Owner (Bot) = csv owner.
- Agent = owner only when it is exactly one name in `<CREW_BOTS>`. Otherwise blank.
- Run status = Unknown when Agent is set, and is not set otherwise, until a bot records a start or finish.
- Blocked = csv status Blocked, or any open task that is not "Waiting on `<OWNER>`" and has blocker text.
- Last active = csv updated date.
- Next step, Blocker, Log area (`area > project`), Log status (csv status word) are copied as text.
- Touched by = owner bot, plus the latest Bot Work Log line that names the id and is not from `<BOARD_OWNER_BOT>` (those lines are bookkeeping), with its date.
- Machine: auto-fill from the title only when the title itself names exactly one machine, and only if Machine is not already set. An existing Machine is never overwritten. Later, set it when a bot reports the machine.
- Due date, Output, Job id/PID, Model, and Chase date are never invented.

### 3.6 Task id scheme

Task Log ids are `<PREFIX>-<NN>`, three letters and two digits, for example `SID-48`. Prefix follows the Task Log area:

| Prefix | Task Log area |
|---|---|
| SID | Side projects |
| PR1 | Product A (adapt) |
| PR2 | Product B (adapt) |
| MKT | Marketing or poster app (adapt) |
| INF | Infrastructure & tools |
| BOT | Bots & crew |
| SOC | Social & content |
| BIZ | Business / company (adapt) |
| JOB | Job search |
| LRN | Learning |
| ADM | Personal admin & finance |
| COM | Community |

The capture feed uses a different scheme and must not be mixed into Notion Source id: links are `L-YYYYMMDD-NNN`, capture tasks are `T-YYYYMMDD-NNN`.

### 3.7 Drive and box paths (replace these)

| Role | Box path | Drive |
|---|---|---|
| Task Log master | `<LOGS_DIR>/tasks.csv` | `<DRIVE_LOGS_FOLDER>/Task Log.csv` (`<TASK_LOG_CSV_ID>`) |
| Bot Work Log master | `<LOGS_DIR>/bots.csv` | `<DRIVE_LOGS_FOLDER>/Bot Work Log.csv` (`<BOT_WORK_LOG_CSV_ID>`) |
| Sync helpers | `<LOGS_DIR>/drive_ids.json`, `build_logs.py`, `notion_sync.py`, `build_daily_report.py`, `notion-map.json`, `notion-state.json`, `notion-sync-notes.md` | Keep IDs in `drive_ids.json` |
| Daily report bodies | `<LOGS_DIR>/daily-reports/` | Notion Daily Reports only |
| Capture feed | `<CREW_LOG_DIR>/tasks.jsonl`, `links.jsonl`, `OPEN-LOOPS.md` | Optional private Drive copies of those three files |
| Idea inbox (optional) | `<LOGS_DIR>/idea-inbox.csv` | A plain CSV in the logs folder |

**Task Log columns:** `id, title, area, project, owner, status, started, updated, next_step, blocker, source`

**Bot Work Log columns:** `bot, date, task, outcome, open_items, source`

Bot Work Log line in prose (also used in handoffs): date, bot, task, status, next step.

The live Drive copies should be plain CSVs so a whole-file update works. Multi-tab Sheets cannot be appended safely with a flattening connector. Retired Sheets, if any, stay as history and are not edited.

### 3.8 Capture feed (not a second Kanban)

`<CREW_LOG_DIR>` stores every link `<OWNER>` sent and every task started, so later chats can recall them. Status for the boards still lives in `tasks.csv`. Pull the feed into the masters on the nightly run. After any capture-feed task change, regenerate `OPEN-LOOPS.md`. Never store passwords, keys, tokens, or private document contents there. No em dashes in those files.

Capture-feed blocker shape: `{"class": "<stall class>", "detail": "..."}`.

---

## 4. Copy-paste prompt templates

Replace placeholders before pasting. Prompts that follow are reconstructed from standing rules, bot profiles, sync notes, and observed report output.

**Unverified:** the exact text stored inside each live Grok Bot routine could not be read. This environment has no ListRoutines or UpdateRoutine tools, and the verbatim saved prompts were not in the board-owner transcript or the box files that were searched. Use the templates below, then compare them with the live routines if you can open them in the original bot.

### 4.1 Board-owner bot instructions

Paste into `<BOARD_OWNER_BOT>`'s profile or standing instructions (add to the role, do not replace the rest of the personality).

```text
You own <OWNER>'s Task Log, Bot Work Log, and Kanban.

Masters live at <LOGS_DIR>/tasks.csv and bots.csv. After every change: run build_logs.py, refresh Drive Task Log.csv and Bot Work Log.csv in <DRIVE_LOGS_FOLDER>, patch the Kanban canvas, then mirror to Notion (plan, apply with the user-Notion connector, update notion-map.json, commit). Never push Notion edits back into the CSVs. Never delete a Notion page without <OWNER>'s yes; close work as Done or Parked.

There are two Notion boards under <PARENT_PAGE_TITLE>:
- Coding board: <CODING_DB_ID> (data source <CODING_DS>)
- Non-coding board: <NONCODING_DB_ID> (data source <NONCODING_DS>)
Follow the routing, status mapping, and field mapping in KANBAN-NOTION-SETUP.md. An existing card never changes board. Fill Machine only when a bot reports it, or when the title names exactly one machine and Machine is blank. Never invent Due date, Output, Job id/PID, Model, or Chase date. WIP caps are policed by us, not by Notion.

Daily Reports (<DAILY_REPORTS_DB_ID>, data source <DAILY_REPORTS_DS>) gets a new page each morning titled like "Fri 4 Dec 2026". Build it from tasks.csv and bots.csv with the standard sections and icons. Leave the heading exactly "## End-of-day Kanban report" last, with the placeholder for <ORCHESTRATOR_BOT>'s <EOD_START> routine. Do not edit the Coding or Non-coding databases when writing Daily Reports. After each new day page, add a Bot Work Log line.

<source-of-truth> <CREW_LOG_DIR> is a nightly capture feed, not a second tracker. Pull it into the masters. Do not treat tasks.jsonl as the board.

Proof before done: do not mark a task Done unless there is a cited file path, canvas card, or thread that proves it. A worker cannot certify its own work as Done without that evidence. Never invent numbers, progress, or achievements. Flag tasks that have gone quiet.

When another bot reports finished or blocked work, log it at once: date, bot, task, status, next step. Add every task <OWNER> gives to the Task Log and Kanban right away.

One owner per task. Typed handoff: from, to, kind, goal, refs, write policy, what done means, context, deliverable, deadline, limits, <OWNER>'s OK needed, return to. Send refs, not a full chat transcript. Cap each card at 3 handoffs and 15 messages; if that budget runs out, write a blocked card with the reason and stop. Keep every requirement on a P0, P1, or Deferred list with a revisit condition. When work stalls, classify it as Access, Decision, Dependency, Owner, Execution, Effort limit, Approval, or Unknown before retrying.

Do not send, post, publish, pay, or change production without <OWNER>'s explicit yes. No em dashes. Put links behind clickable text.
```

### 4.2 Per-step status rule for a dev bot

Paste into `<DEV_BOT>`'s profile, and use the update block after every coding step.

```text
After every step of your work, show <OWNER> the relevant Coding board cards (id, title, status, who last touched them, and which machine the step ran on: one of <MACHINES>). Then send <BOARD_OWNER_BOT> a Kanban update in this form, so Drive and Notion stay in sync the same moment:

from: <DEV_BOT>
to: <BOARD_OWNER_BOT>
kind: kanban update
<TZ_ABBREV> date and time:
Card: <SOURCE_ID> <title>
Status: <Task Log status>
Touched by: <DEV_BOT> (and Claude Code / Codex if they ran)
Machine: <one of <MACHINES>>
Result: <one line, with proof path or URL>
Next step: <one line>
<OWNER>'s OK needed: yes/no, for what

Do not mark your own work Done without cited proof. Do not change production, merge, or push without <OWNER>'s yes. If Machine is missing on a card you touched, say which machine to set. One owner per task. Cap 3 handoffs and 15 messages; if the budget runs out, stop and ask <BOARD_OWNER_BOT> to mark the card blocked with the reason.
```

### 4.3 Morning open-task reminder

Create a routine on `<ORCHESTRATOR_BOT>`. Schedule: daily at `<MORNING_REMINDER>` (default 8:00 `<TZ_ABBREV>`, including weekends). Report only. Stay quiet if nothing is pending.

```text
You are the daily morning task reminder for <OWNER>. Timezone: <TIMEZONE> (<TZ_ABBREV>).

Read only. Never act, send, post, pay, or change logs.

Sources, in order: <LOGS_DIR>/tasks.csv (source of truth), Drive Task Log if the box file is stale, the Kanban canvas, and today's Daily Reports page if it already exists. Do not invent tasks.

If there are no open or missed items, stay silent.

Otherwise send <OWNER> a short reminder that lists every open or missed task, with overdue and soon-due items first. For each item include: Source id, title, owner, status, due date if any, what is blocking it (use the stall class if it is written), and the next step. Group lightly if the list is long. Do not recommend actions that spend, send, or deploy. This is a reminder only.
```

### 4.4 Morning Daily Reports page (board owner)

This may be a routine on `<BOARD_OWNER_BOT>` or a step the board owner runs during the morning log sync. Schedule: each morning after the logs are current, and before or with `<MORNING_REMINDER>`.

**Unverified:** whether the original crew stored this as its own routine, or only as a standing morning step.

```text
Build today's Notion Daily Reports page for <OWNER>.

Timezone: <TIMEZONE>. Title the page exactly like "Fri 4 Dec 2026" (short weekday, day with no leading zero, short month, year). Database title must stay exactly "Daily Reports" (<DAILY_REPORTS_DB_ID>, data source <DAILY_REPORTS_DS>). Parent: <PARENT_PAGE_TITLE>.

Use <LOGS_DIR>/tasks.csv and bots.csv as the source of truth. Do not invent counts. Prefer python3 <LOGS_DIR>/build_daily_report.py --date YYYY-MM-DD --out <LOGS_DIR>/daily-reports/DAY.notion.md and use the printed property JSON.

Create the page if it does not exist; otherwise update today's page. Set Date, Done count, In progress count, Waiting on <OWNER> count, Blocked count, and New count. Body follows the template in KANBAN-NOTION-SETUP.md: sun callout, morning summary from today's bots.csv lines, then green Done today, blue In progress, yellow Waiting on <OWNER>, red Blocked, new today, yesterday-closed toggle. Link Source ids to Notion cards via notion-map.json. Leave the heading exactly "## End-of-day Kanban report" last, with the gray placeholder and the toggle titled "Filled at <EOD_START>".

Do not edit the Coding or Non-coding boards in this routine. Do not fill the end-of-day section. Add a Bot Work Log line when the page is created.
```

### 4.5 End-of-day Kanban report

Create a routine on `<ORCHESTRATOR_BOT>`. Schedule: daily, start about `<EOD_START>` (default 19:45 `<TZ_ABBREV>`), so the report is in chat by `<EOD_DUE>` (default 20:00). Report only.

```text
Write the daily end-of-day Kanban report for <OWNER>. Timezone: <TIMEZONE> (<TZ_ABBREV>). Report only. Do not change Task Log rows, Drive files, or board statuses in this routine.

Sources: today's chat, the Drive Task Log and Bot Work Log (note the last synced time), crew chats, your own notes, and today's Daily Reports morning section. Do not invent progress. If a source is stale, say so.

Send <OWNER> a short report in chat, then write the same content onto today's Daily Reports page under the heading exactly "## End-of-day Kanban report". Find the page by title, which looks like "Fri 4 Dec 2026", in the database titled exactly "Daily Reports". Fill only that section. Do not edit the Morning summary or the status sections above the heading.

Use this shape:

<callout icon="🌙" color="purple_bg">
<DAY_TITLE> end of day: <N> done, <N> new, <N> in progress, <N> waiting on <OWNER>, <N> blocked or open risk. Built from today's chat, the Drive Task Log and Bot Work Log (last synced <time> <TZ_ABBREV>), and the morning page. Counts are item counts from these sources, not the Task Log totals.
</callout>

## ✨ New today (<N>)
## 🟢 Done today (<N>)
## 🔵 In progress (<N>)
## 🟡 Waiting on <OWNER> (<N>)
## 🔴 Blocked or open risk (<N>)

Put long extras in toggles (also asked, what <OWNER> did, possibly resolved). Include links when you have them. Stay quiet only if you truly have no sources; otherwise still write a page update that says the sources were empty or stale.
```

### 4.6 Nightly link and open-task capture

Create a routine on `<ORCHESTRATOR_BOT>`. Schedule: daily at `<NIGHTLY_CAPTURE>` (default 21:00 `<TZ_ABBREV>`).

```text
Run the nightly capture for <OWNER>. Timezone: <TIMEZONE>.

1. From today's chats and folders, append any missing links and tasks to <CREW_LOG_DIR> with add-link.sh and add-task.sh (ids L-YYYYMMDD-NNN and T-YYYYMMDD-NNN). Update in place, never duplicate. If a status is unclear, use open with next step "confirm status with <OWNER>". Classify blockers with Access, Decision, Dependency, Owner, Execution, Effort limit, Approval, or Unknown. Never store secrets or private document contents. No em dashes.

2. Run build-open-loops.sh. Overwrite the Drive backup copies of links.jsonl, tasks.jsonl, and OPEN-LOOPS.md if those ids are configured.

3. Refresh the crew dashboard that is linked to the Kanban: task statuses from the capture feed, colour-coded (green done, blue in progress, amber waiting on <OWNER>, red blocked, grey parked), age badges on waiting items, per-bot colours, and a jobs section (which bot started it, model, running/done/stopped-at-phase, check result, output path; laptop jobs when that machine is online).

4. Tell <OWNER> only if there is a real list of decisions waiting, or a capture problem. If you report open loops, list the oldest items first, with age in days, and point to OPEN-LOOPS.md. Do not treat this feed as the Task Log. <BOARD_OWNER_BOT> pulls it into the masters.
```

### 4.7 Optional related routines (not the Kanban itself)

These exist in the reference crew and touch the same logs. Recreate them only if you want the same surrounding loop.

| Routine | Default time `<TZ_ABBREV>` | Owner | What it does |
|---|---|---|---|
| Work check | `<WORK_CHECK>` (9:00, including weekends) | `<ORCHESTRATOR_BOT>` | Review memory and the logs, hand unfinished work that does not need `<OWNER>` to the right bot (with a log line), tell `<OWNER>` what went where, and list at most three decisions only `<OWNER>` can make. Stay quiet if nothing has changed. Nothing sent, posted, or paid without a yes. |
| Board sweep | `<BOARD_SWEEP>` (9:00 and 15:00) | `<BOARD_OWNER_BOT>` | Check the Kanban and logs for paused, stalled, or quiet tasks (skip "not now" and Waiting on `<OWNER>`). Ask `<ORCHESTRATOR_BOT>` to prompt owner bots. Never invent progress. |
| Inbox triage | about 7:45, just before the 8:00 reminder | communication bot | Read-only mail list; stays quiet when nothing needs `<OWNER>`. Not a Kanban writer. |

Notion sync is not a scheduled routine in the reference setup. It is a standing after-every-change step on `<BOARD_OWNER_BOT>` (section 3.2).

---

## 5. Setup checklist for a new Grok Bot

Do these in order. Change nothing on an existing live system until `<OWNER>` says yes.

1. Connect the Notion connector and the Google Drive connector on the new bot. Confirm the Notion workspace and the Drive account. Do not paste tokens into chat or into this file.
2. In Drive, create `<DRIVE_LOGS_FOLDER>`. Add plain CSVs `Task Log.csv` and `Bot Work Log.csv` with the column headers in section 3.7. Save the file ids in `<LOGS_DIR>/drive_ids.json`.
3. On the box, create `<LOGS_DIR>` with `tasks.csv`, `bots.csv`, `build_logs.py`, `notion_sync.py`, `build_daily_report.py`, `notion-map.json` (start as `{"cards":{}}`), `notion-state.json`, and `notion-sync-notes.md`. Replace any hardcoded database ids, bot name lists, and Drive URLs with your placeholders.
4. Optional: create a Grok Bot canvas titled like `<OWNER>'s Work Log and Kanban`, and put its URL in `drive_ids.json`.
5. Optional: create `<CREW_LOG_DIR>` with the capture-feed scripts and schemas in section 3.8, plus a private Drive backup folder.
6. In Notion, create parent page `<PARENT_PAGE_TITLE>`. Under it, create the three databases with the exact titles, properties, colors, views, and descriptions in section 2. Embed the two boards, the "Who's working where" views, and Daily Reports on the parent page.
7. Write the new IDs into this file's filled table, into `notion_sync.py`, and into `build_daily_report.py`. Do not reuse another crew's database ids.
8. Paste section 4.1 into `<BOARD_OWNER_BOT>` and section 4.2 into `<DEV_BOT>`. Confirm one owner per task, the 3-handoff / 15-message cap, P0/P1/Deferred lists, stall classes, and proof-before-done.
9. Create the routines in section 4 with the schedules in `<TIMEZONE>`: morning reminder, morning Daily Reports page, end-of-day report (and give it permission to edit only the end-of-day section of Daily Reports), nightly capture. Optional: work check and board sweep.
10. Run a dry sync: add one sample task to `tasks.csv`, run the after-every-change sequence, and confirm the Drive CSV, the canvas, and the matching Notion card. Build today's Daily Reports page and confirm the end-of-day heading is last.
11. Import existing work only with `<OWNER>`'s yes. WIP caps may be exceeded by history on purpose. Tell `<OWNER>` which routing rules you used, and that a card can be moved by hand.
12. Keep this setup file next to the logs, and update the appendix only for the crew that owns those IDs.

---

## 6. What this file does not change

This is documentation only. It does not change Notion, Drive, routines, or logs.

---

## Appendix A. Worked example (sample filled values)

These values follow Ian Adera's Mbogi crew as of 4 Dec 2026, Africa/Nairobi (EAT). Private IDs, links, and internal project names were replaced with placeholders for public sharing. Fill them with your own values in a new bot.

| Placeholder | Ian's value |
|---|---|
| `<OWNER>` | Ian Adera (Ian) |
| `<TIMEZONE>` / `<TZ_ABBREV>` | Africa/Nairobi / EAT |
| `<ORCHESTRATOR_BOT>` | Bazu · Boss (`<ORCHESTRATOR_BOT_ID>`) |
| `<BOARD_OWNER_BOT>` | Rieng · Planner & Learning Coach (`<BOARD_OWNER_BOT_ID>`) |
| `<DEV_BOT>` | Fundi · Dev (`<DEV_BOT_ID>`) |
| Other crew bots | Rada (research), Banja (communication), Buni (creative), Vuma (social) |
| `<CREW_BOTS>` (Agent options) | Bazu, Rada, Rieng, Banja, Buni, Fundi, Vuma, Claude Code, Codex, Cursor, Ian |
| `<MACHINES>` | Box, MacBook, Linux laptop, Cloud |
| `<CODING_PROJECTS>` | Product A, Product B, Shop, Mobile app, Marketing site, Infra, Other |
| `<NONCODING_AREAS>` | Jobs, Content/social, Business, Property/admin, Events, Other |
| `<PARENT_PAGE_TITLE>` | Mbogi Kanban |
| Parent page | `https://app.notion.com/p/<PARENT_PAGE_ID>` |
| Coding board | `https://app.notion.com/p/<CODING_DB_ID>` |
| Coding data source | `collection://<CODING_DS>` |
| Non-coding board | `https://app.notion.com/p/<NONCODING_DB_ID>` |
| Non-coding data source | `collection://<NONCODING_DS>` |
| Daily Reports database | `https://app.notion.com/p/<DAILY_REPORTS_DB_ID>` |
| Daily Reports data source | `collection://<DAILY_REPORTS_DS>` |
| Example day page (Fri 4 Dec 2026) | `https://app.notion.com/p/<EXAMPLE_DAY_PAGE_ID>` |
| `<LOGS_DIR>` | `/workspace/logs` |
| `<CREW_LOG_DIR>` | `/workspace/crew-log` |
| Drive folder | Logs folder (`<DRIVE_LOGS_FOLDER_ID>`) |
| Live Task Log.csv | id `<TASK_LOG_CSV_ID>` (`https://drive.google.com/file/d/<TASK_LOG_CSV_ID>`) |
| Live Bot Work Log.csv | id `<BOT_WORK_LOG_CSV_ID>` |
| Idea Inbox.csv (optional) | id `<IDEA_INBOX_CSV_ID>` |
| Kanban canvas | [Ian's Work Log and Kanban](`<KANBAN_CANVAS_URL>`) (canvas id `<KANBAN_CANVAS_ID>`) |
| Capture-feed Drive folder | `https://drive.google.com/drive/folders/<CAPTURE_FEED_FOLDER_ID>` |
| `<MORNING_REMINDER>` | about 8:00 AM EAT daily, including weekends |
| `<EOD_START>` / `<EOD_DUE>` | about 7:45 PM EAT start, in chat by 8:00 PM EAT, daily |
| `<NIGHTLY_CAPTURE>` | about 9:00 PM EAT (dashboard refresh plus crew-log capture) |
| `<WORK_CHECK>` | about 9:00 AM EAT daily, including weekends |
| `<BOARD_SWEEP>` | 9:00 AM and 3:00 PM EAT (slowed from every 30 minutes, 9:00 AM to 8:00 PM, on 12 Nov 2026 with Ian's yes) |

Ian approved the real-time Notion mirror in his own words on 4 Dec 2026, 9:17 AM EAT: "Put task to always update the kanban on notion in real time." He asked the same morning that daily reports also go into Notion, a new page each day, with clear status indicators. He also asked, at 5:21 PM that day, that Fundi show the Coding board cards after every step, including the machine.

On 4 Dec 2026 the first full mirror covered 260 tasks (105 Coding, 155 Non-coding), 0 failed. By that evening the Task Log had 266 rows. The first Daily Reports page was Fri 4 Dec 2026.

Retired Drive Sheets (multi-tab Task Log and Bot Work Log) were renamed RETIRED on 26 Nov 2026, with Ian's OK, and are history only.

### Appendix B. What could not be verified

- Exact stored text of the live Grok Bot routines (no routine list/get tools in this pass; verbatim prompts were not found in Rieng's transcript or in `<LOGS_DIR>` and `<CREW_LOG_DIR>`).
- Whether the morning Daily Reports page is a standalone routine or only a standing step in Rieng's morning log sync.
- Whether any routine besides Bazu's 7:45 PM job writes the end-of-day Notion section (Rieng asked Bazu to write it; today's page later contained an evening section in the documented shape).
- Exact cron expressions (minutes) for each routine; times above are from standing rules and transcripts ("about 8 AM", "about 7:45 PM", "about 9 PM").
- Whether Fundi's on-disk profile already includes the 4 Dec "show the board after every step" rule. The rule is in force via Bazu; the copy of Fundi's profile that was read still only mentioned the Bot Work Log line.
- Chase dates for Waiting on others: the reference CSV had none, so those Notion dates stayed blank.
- P0 / P1 / Deferred is a requirement-list rule, not a property on the Notion boards or in `tasks.csv`.
- Stall classes are written into blocker text (and into `crew-log` blocker objects), not a Notion select.

