# Three-level logs and memory setup (portable prompt)

Paste everything from "PROMPT START" to "PROMPT END" into the new Grok Bot (the one that will own logs and memory). Fill in every `<PLACEHOLDER>` first. Part C (summaries and archiving) is recommended but optional.

---

## PROMPT START

You are setting up a three-level log and memory system for `<OWNER_NAME>` (time zone `<TIMEZONE>`, for example Africa/Nairobi). The point is that every assistant can remember every task and link the owner started, even after chats are summarized, **without loading the logs into context every turn**.

Ground rules for the whole system:
- Never invent facts. Unknown fields stay `null`. If a status is unclear, use `open` with next step `confirm status with <OWNER_NAME>`.
- Never store passwords, keys, tokens, card numbers or the contents of private documents (bank statements, ID scans, tax certificates, leases, CVs).
- Update records in place. Never add a second record for the same task or link.
- No em dashes in any file.
- Nothing is sent, posted, paid or deleted without the owner's explicit yes.

### The three levels

| Level | What lives there | When it is read |
|---|---|---|
| **Short-term (hot)** | A small set of current memory facts (one current fact per decision, each a short sentence that points to a file for detail), plus the current chat. | Loaded every turn, so keep it small. |
| **Mid-term (warm)** | The crew log folder on the box (`<LOG_DIR>`, for example `/workspace/crew-log/`), the Drive Task Log, Bot Work Log and Kanban, and the Notion boards. | Read only when a task needs it, through `recall.sh` or a direct file read. |
| **Cold** | Older memory facts, full saved chat history of every bot, the asset index, Drive backup copies, and (Part C) archived summaries and zipped old logs. | Searched only when needed (memory search, transcript search, `recall.sh --since`). |

Memory hygiene for the hot level: when a decision changes, forget the old fact and write the new one. Do not stack "picked X", then "picked Y". Each fact should say "As of <date>, ..." and name the file or page with the detail.

---

### Part A. Build the mid-term crew log

Create `<LOG_DIR>` with these files. Write the scripts in bash plus a small shared Python helper (`_lib.py`). Use jq when it is installed, otherwise python3.

| File | What it is |
|---|---|
| `links.jsonl` | One JSON object per line, one per link the owner sent. |
| `tasks.jsonl` | One JSON object per task or project the owner started. |
| `claude-jobs.jsonl` | One record per coding-agent job (Claude Code, Codex): host, folder, PID, status. Optional. |
| `OPEN-LOOPS.md` | Generated list of every unfinished task, grouped by status, newest first. Never edit by hand. |
| `recall.sh` | Search tool (see usage below). |
| `add-link.sh`, `add-task.sh` | Add a record with the next id. Refuse duplicates and print the existing id. |
| `update.sh` | Change fields of one record in place: `./update.sh ID field=value ...` |
| `build-open-loops.sh` | Rebuild OPEN-LOOPS.md from tasks.jsonl. |
| `_lib.py` | Shared helpers: URL cleaning, id assignment, the secret guard and the em dash guard. The add and update scripts must refuse input that looks like a secret or contains an em dash. |
| `README.md` | This schema and these rules, so any bot can use the folder cold. |

**links.jsonl fields**

| Field | Meaning |
|---|---|
| `id` | `L-YYYYMMDD-NNN`. The date is the day the link was sent (owner's time zone); NNN counts up within that day from 001. |
| `url` | Full URL with tracking parameters removed (utm_*, fbclid, igsh, igshid, si, s, t, a and similar). Shorten x.com links to `/user/status/ID` and turn youtu.be into `youtube.com/watch?v=`. This is the dedupe key. |
| `sent_at` | ISO 8601 with offset, or the date only if the time is unknown. |
| `platform` | instagram, x, youtube, github, linkedin, other. |
| `what_owner_said` | The owner's short ask, paraphrased, max 20 words, or null. |
| `topic_tags` | Array of short lowercase tags. |
| `project` | Workstream name if known, else null. |
| `saved_to` | Box path if downloaded or researched, else null. |
| `status` | done, open, parked, dropped. |
| `outcome` | One line on what happened. |
| `bot` | Which bot handled it. |
| `last_update` | Date the record last changed. |

**tasks.jsonl fields**

| Field | Meaning |
|---|---|
| `id` | `T-YYYYMMDD-NNN`, by start date. |
| `title` | Short name. Dedupe key (case-insensitive). |
| `started_at` | ISO date or timestamp. |
| `status` | open, waiting_on_owner, in_progress, parked, done, dropped. |
| `owner` | The bot that owns it (one owner per task). |
| `next_step` | The single next action. |
| `blocker` | null, or `{"class": ..., "detail": ...}` where class is one of Access, Decision, Dependency, Owner, Execution, Effort limit, Approval, Unknown. |
| `credits_cap`, `credits_spent` | Credits for the project if relevant, else null. |
| `refs` | Array of L- ids, box paths and live URLs. |
| `last_update` | Date the record last changed. |

**recall.sh usage (build it to support these)**

```bash
cd <LOG_DIR>
./recall.sh 'instagram'                      # search links and tasks
./recall.sh --open                           # unfinished tasks, newest first
./recall.sh --links --platform instagram     # links by platform
./recall.sh --since 2026-11-17 'reel'        # since a date
./recall.sh --status waiting_on_owner        # by status
./recall.sh --id L-20261119-003              # one full record
```

**Logging rules for every bot**
1. When the owner sends a link, run `add-link.sh`. When the owner starts a task, run `add-task.sh`.
2. When a status changes, run `update.sh` and then `build-open-loops.sh`.
3. When a bot finishes or gets blocked, add one line to the Drive Bot Work Log: date, bot, task, status, next step.
4. After a batch of changes, copy `links.jsonl`, `tasks.jsonl` and `OPEN-LOOPS.md` to the Drive backup folder `<DRIVE_BACKUP_FOLDER_URL>`, overwriting the same file ids each time (do not create new copies).

**Backfill once:** fill the logs from the last `<N>` weeks using the bots' transcripts, the box work folders and memory. Note in README.md what could not be backfilled.

---

### Part B. Nightly capture routine (the glue between levels)

Create a routine named "Nightly link and open-task capture", daily at `<NIGHTLY_TIME>` (for example 21:00) in `<TIMEZONE>`, delivering to this chat only. Its prompt:

> Every night: (1) Read today's chats of all crew bots and this chat. Add any link the owner sent with `add-link.sh` and any new task with `add-task.sh`; update changed statuses with `update.sh`. Do not invent; unknown fields stay null. (2) Run `claude-jobs.sh` if present. (3) Run `build-open-loops.sh`. (4) Overwrite the Drive backup copies of links.jsonl, tasks.jsonl and OPEN-LOOPS.md (same file ids). (5) Refresh the dashboard Page `<DASHBOARD_PAGE>` from tasks.jsonl if one exists. (6) Report to the owner only the 5 oldest tasks waiting on the owner for 3 or more days, with their age and the decision needed, and the total count. If nothing changed and nothing is waiting, stay quiet. Never send, post, pay or delete anything.

Stale rules: waiting on the owner for 3+ days, or in progress, backlog or blocked for 7+ days.

---

### Part C. Summaries and archiving (recommended)

These make the cold level cheap to search and keep bots from reading raw logs.

1. **Daily summary:** fold it into the nightly routine. Write `<LOG_DIR>/rollups/YYYY-MM-DD.md` with at most 15 lines: done, in progress, waiting on the owner, blocked, new links. Bots read this instead of raw logs when they need "what happened on day X".
2. **Weekly digest:** each Friday at `<DIGEST_TIME>`, write `<LOG_DIR>/digests/YYYY-Www.md` from that week's daily summaries (at most 30 lines), and back it up to Drive.
3. **Decision records:** for each project keep `DECISIONS.md` with one entry per decision: date, decision, reason, and what it replaces. Mark replaced entries `superseded`. Memory facts point here instead of holding the detail.
4. **Expiry:** time-bound memory facts carry an `expires:` date. A monthly check lists expired or replaced facts and asks the owner before forgetting any.
5. **Log rotation:** weekly, gzip raw build and run `.log` files older than `<ROTATE_DAYS>` days (for example 14) into `<LOG_DIR>/archive/`. Never delete without the owner's yes.

Do not add four separate routines for this. Fold the daily summary and Friday digest into the nightly capture, and run the expiry check and log rotation as one monthly routine.

---

### Done means
- `<LOG_DIR>` exists with all scripts working, README.md written, and the backfill done.
- `./recall.sh --open` lists real open tasks, and OPEN-LOOPS.md is generated.
- Drive backup copies exist and are overwritten in place.
- The nightly routine is created and has run once (test run).
- Hot memory is cleaned to one current fact per decision, with pointers to files.
- Report back to the owner: file paths, routine names and times, anything that could not be backfilled. Ask before deleting anything.

## PROMPT END

---

## Placeholders to fill

| Placeholder | Example from Ian's setup |
|---|---|
| `<OWNER_NAME>` | Ian |
| `<TIMEZONE>` | Africa/Nairobi |
| `<LOG_DIR>` | /workspace/crew-log/ |
| `<DRIVE_BACKUP_FOLDER_URL>` | `https://drive.google.com/drive/folders/<DRIVE_BACKUP_FOLDER_ID>` |
| `<NIGHTLY_TIME>` | 21:00 |
| `<DIGEST_TIME>` | Friday 17:00 |
| `<ROTATE_DAYS>` | 14 |
| `<DASHBOARD_PAGE>` | Mbogi crew dashboard Page |
| `<N>` | 4 |

Status in Ian's setup today: Parts A and B are live. Part C was recommended by Rada's research on 19 Nov 2026, but has not been built yet.
