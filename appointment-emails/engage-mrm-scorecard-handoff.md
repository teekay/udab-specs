---
kind: handoff
status: done
area: appointment-emails
updated: 2026-12-21
repos: [udab-server, udab-client]
summary: "Engage's own developer guide to its MRM scorecard (2026-12-15): the system the Hub MRM tab was ported from."
---

> Received from the client 2026-12-21, kept verbatim below. It describes **Engage** (Vercel/Supabase),
> not uDab: every file path in it is Engage's. Our port is [hub-mrm-tab.md](hub-mrm-tab.md).

# The MRM scorecard (Labs → Success Lab → MRM scorecard): developer guide

*Written 2026-12-15 for a developer picking up this page. It covers what every number on the
screen means, where the data comes from and how it gets to the browser.*

The running history of decisions lives in `docs/kb/results-gong.md`, section **"The MRM scorecard —
every Monthly Results Meeting on the Gong tape, scored (2026-11-06)"**. Read that section, and
`docs/kb/conventions.md`, before you change anything here (see `CLAUDE.md`).

---

## 1. What the page is

- **How you get there:** the top bar's **Labs** tab (`#/success`, `js/views/success.js`) → the
  **📋 MRM scorecard** chip (shown on the Success Lab, hidden on the Sales Lab) → **`#/mrm`**.
  The route sits in `js/app.js` (`{ re: /^\/mrm$/, view: renderMrm, tab: "success" }`), so the Labs tab
  stays lit while you are on it.
- **What it shows:** every **Monthly Results Meeting (MRM)** on the Gong tape since July 2026. A model
  reads each one and scores it against the house **10-point minimum standard**. The page rolls the
  scores up **VP → success manager → account manager**, using each meeting's **Salesforce account**.
- **Who sees what:** *leaders* (roles `manager`, `trainer`, `admin`, `success`; a VP reads as admin)
  see the whole floor. Everyone else sees only the meetings they ran, with no VP or manager pickers
  and no VP roll-up.

## 2. Files at a glance

| Layer | File | Job |
| --- | --- | --- |
| Route | `js/app.js` | `#/mrm` → `renderMrm`, lights the Labs tab |
| View (wiring) | `js/views/mrm.js` | Fetches once per window, keeps the view in `sessionStorage`, wires clicks, opens a meeting, CSV download, "Score now" |
| View (pure HTML) | `js/views/mrm-ui.js` | Builds every part of the page from the folded data. Has no network calls. |
| Shared fold (pure) | `js/lib/mrm-fold.js` | The 10 items, call types, churn keys, PSS words, time windows, `statOf`, `mrmFold`, `fitView`, colour tones. **Both the server and the page import it**, so a number is always counted and labelled the same way. |
| Server (I/O) | `api/_mrm.js` | Actions `mrmReport`, `mrmMeeting`, `mrmRun`; the scoring run `scoreBacklog`; reads of the org chart (`readOrg`) and the accounts (`readAccounts`) |
| Server (pure) | `api/_mrm-report.js` | The prompt (`MRM_PROMPT`), which meetings get read (`isCandidate`), the transcript cut (`transcriptOf`), reply checks (`cleanScore`), who ran the call (`whoRan`), placing a meeting on its account (`accountPlaceOf`), and the light row sent to the browser (`compactRow`) |
| Router | `api/training.js` | `mrmAction(...)` is checked for every `/api/training` call |
| Cron | `api/gong-sync.js` (`mode === "mrm"`), `vercel.json` | `/api/gong-sync?mode=mrm` on `11-59/15 * * * *` |
| Schema | `supabase/mrm-scores.sql` | Table `mrm_scores` (applied to production 2026-11-06) |
| Tests | `test/mrm-report.test.js`, `test/mrm-view.test.js`, `test/mrm-run.test.js`, `test/mrm-account.test.js` | 39 tests, all passing on 2026-12-15 |

## 3. The pipeline, end to end

```
Gong (fetched through AIQ)       api/_gong-aiq.js  → client_meetings rows (transcript in `lines`, people in `participants`,
                                                    linked Salesforce ids in `gong.sf` / `gong.crm`)
   │
   ▼  first analysis pass        api/gong-sync.js  → client_meetings.analyzed = true, plus dept and meeting_type tags
   │
   ▼  MRM scorer (cron, 15 min)  api/_mrm.js scoreBacklog → one model call per meeting → mrm_scores (one row per meeting READ)
   │
   ▼  page load                  /api/training {action:"mrmReport", window}
   │                               reads mrm_scores (light columns only, never a transcript)
   │                               + org chart  (sync_state 'sf:org' + team_roster)
   │                               + accounts   (ccm_accounts.vals.successLead + clients.data.account_owner …)
   │                               → places each meeting under VP / manager / AM → light rows
   ▼
browser                          js/lib/mrm-fold.js mrmFold(rows, filters) → js/views/mrm-ui.js draws the page
```

### 3.1 Where the meetings come from

`client_meetings` holds Gong calls, fetched through AIQ (`api/_gong-aiq.js`). Each row's id is the Gong
call id. The fields that matter here:

- `title`, `account_name`, `host_name` (the loudest internal speaker)
- `participants[]` (`name`, `title`, `affiliation: "internal" | external`)
- `lines[]` (`who: "Us" | client`, `name`, `text`)
- `started_at`, `duration_min`
- `dept` and `meeting_type`, tagged by the first analysis pass in `api/gong-sync.js`
- `gong.sf` / `gong.crm`: the Salesforce objects the call is linked to

### 3.2 Which meetings get read (`isCandidate`, `api/_mrm-report.js`)

The scorer only looks at meetings that meet all of these:

1. `analyzed = true`.
2. `started_at >= MRM.SINCE` (`2026-07-01`; the tape begins 2026-07-06).
3. **If the title calls it an MRM, it is always read**, whatever its lane or type says. The test is
   `MRM_TITLE`: "MRM" as a whole word, or "monthly results", "results meeting", "monthly review" or
   "monthly recap". The lane and type tags are an AI's guess and were wrong on 84 MRMs.
4. Otherwise it is skipped when `dept` is `sales` or `ipm` (`SKIP_DEPTS`), or `meeting_type` is
   `kickoff` or `training` (`SKIP_TYPES`).

Everything that passes is **read**, and the model decides whether it really was an MRM.

### 3.3 Scoring one meeting (`scoreOne` → `promptFor` → `cleanScore`)

- **Transcript** (`transcriptOf`): a header (title, Chicago date, length, the people and their side),
  then every line labelled `[Abstrakt]` or `[Client]`. A long meeting keeps its **first 20,000 chars**
  (`HEAD_CHARS`) and its **last 50,000 chars** (`TAIL_CHARS`) as whole lines, with a note saying the
  middle was cut. Rapport and the agenda happen at the start; the PSS, the referral ask, the recap and
  the next meeting happen at the end.
- **Prompt** (`MRM_PROMPT`) is **the admin's text, word for word**. The model:
  - classifies the call (`callType`: `mrm`, `kickoff`, `progress`, `wrapup`, `portal_demo`, `inbound`
    or `other`)
  - names who led it (`ledBy`)
  - marks the 10 card items, `bonus`, `renewalSave`, the PSS value and scale, sentiment (-100..100),
    churn flags, the summary, issues, wins, vibe, signals and one `coachingNote`
- **Model:** `askJson` in `api/_lib.js` (the app's configured Claude model, env `ANTHROPIC_MODEL`),
  `maxTokens` 2400, with one stricter retry if the reply isn't valid JSON. It costs about **$0.05 a
  meeting** (`MRM.COST_PER_MEETING`, an estimate shown on the page, not a billed figure).
- **Code checks the reply** (`cleanScore`). Code decides; the model only reports:
  - A card item counts **only if it is exactly `true`**.
  - `scored = (callType === "mrm")`. A non-MRM gets `card = null`, `score = null`, no bonus and no
    coaching note.
  - `score` = the number of true items (0–10). **The bonus is never part of the 10.**
  - PSS: a value above 3 forces the 1–5 scale. A value outside its scale is dropped. Values round to
    the nearest 0.5.
  - Sentiment is clamped to -100..100, and lists and strings are trimmed to fixed lengths.
- **Who ran the call** (`whoRan`): the model's `ledBy` is matched against the meeting's **own internal
  participants**: an exact name, then a nickname with the same last name ("Sam" ⟷ "Samuel"), then a
  first name that matches exactly one person. If nothing matches, it falls back to `host_name`. How
  the match was made is stored in `am_via` (`exact`, `nickname`, `first`, `host`, `stated` or
  `none`). A client is never treated as the AM.
- **Account ids** (`accountIdsOf`): the 15-character Salesforce Account ids (`001…`) in `gong.sf` and
  `gong.crm`, stored in `mrm_scores.account_ids`.

### 3.4 The run (`scoreBacklog`, `api/_mrm.js`)

- **Cron:** `/api/gong-sync?mode=mrm`, every 15 minutes from minute 11 (`11-59/15`), with a 200 s
  deadline. Setting env `MRM_SCORE=0` stops the cron.
- **One run at a time:** a `gen_locks` row `"mrm:score"` (6-minute TTL), so the cron and an admin's
  "Score now" never pay for the same meeting twice.
- **Order:** the newest meeting first, **4 at a time** (`MRM.BATCH`), until the deadline.
- **Already done:** a meeting with an `mrm_scores` row at `v >= MRM.V` is never read again. A real
  failure also counts as done.
- **Errors:**
  - A **service error** (credit, 429/5xx, overload, network; the `TRANSIENT` regex) stops the run
    and writes nothing, so the next run picks the meeting up again.
  - A **real failure** is written to the row's `error` with `scored=false`, so one bad transcript
    never blocks the queue.
- **Status:** each run's result (read, mrms, other, failed, transient, remaining, lastError) is saved
  to `sync_state` id **`gong:mrm`**. The page's status line reads it.
- **Rescoring:** a prompt change means bumping `MRM.V`. The next runs then **rescore every meeting,
  and each one is paid**, so it needs the admin's OK.

### 3.5 The table: `mrm_scores` (`supabase/mrm-scores.sql`)

There is one row per meeting **read**, MRM or not. The primary key is `meeting_id`, which references
`client_meetings.id` (on delete cascade). RLS is on with no policies, and access is revoked from
`public`, `anon` and `authenticated`. Only the service role reads it, through `/api/training`.

| Column | Meaning |
| --- | --- |
| `v` | The prompt version (`MRM.V`) the row was scored under |
| `call_type`, `scored` | The model's classification; `scored` is true only for `mrm` |
| `account_name`, `started_at`, `account_ids` | Copied from the meeting (the ids are 15-char Salesforce Accounts) |
| `led_by`, `am_name`, `am_key`, `am_via` | Who ran the call: the model's raw read, then the resolved name, its normalized key, and how it was matched |
| `score`, `card` | 0–10, and `{rapportBuilt: bool, …}` |
| `bonus`, `renewal_save` | The extra point, and the renewal/save-talk flag |
| `pss_value`, `pss_scale` | The number the client gave, and its scale (5 or 3) |
| `sentiment`, `vibe`, `summary`, `signals`, `coaching_note`, `issues`, `wins` | The coach's read |
| `churn`, `churn_count` | `{roiPressure: bool, …}` and how many fired |
| `error`, `scored_at` | A real failure, and when the row was written |

Indexes: `started_at desc`, and `(am_key, started_at desc)`.

## 4. The report read (`mrmReport`, `api/_mrm.js`)

The browser calls `training("mrmReport", { window })`, which is `POST /api/training` with
`{ action: "mrmReport", window }` and the user's JWT. *View as* adds `viewAs` to the body.

1. **Window** → `windowOf(id)` in `mrm-fold.js`. It works in **Chicago days**, as `[fromDay, toDay)`
   turned into UTC instants. Options:

   | Window | Range |
   | --- | --- |
   | `30d` (default) | today−29 to tomorrow |
   | `month` | this month so far |
   | `last` | last calendar month |
   | `90d` | today−89 to tomorrow |
   | `all` | since July |

   No window starts before `2026-07-01`.
2. **Rows:** `mrm_scores` where `started_at` is in the window, light columns only (`LIGHT_COLS`).
   Pages of 1,000 are ordered on `started_at desc, meeting_id` (a unique key, so pages never
   overlap). If the database has no `account_ids` column, it reads the rest without it rather than
   reporting "not set up".
3. **The org chart** (`readOrg`): the Salesforce user snapshot saved in `sync_state` id `sf:org`
   (name, title, manager). If the snapshot is missing or **older than 36 h**, the server makes one live
   Salesforce read (`api/_sf-people.js`), shared by every request in flight, and saves it. `team_roster`
   fills in anyone Salesforce lacks. This gives people their stable ids and **titles** (for example,
   "Director of Partner Success (Outbound)" under each manager's name).
4. **The accounts** (`readAccounts`, cached for 5 min per server instance):
   - **Success Lead** = `ccm_accounts.vals->>successLead`, from the newest month each account has.
     Call Center's Salesforce Account read writes it (`api/_ccm-sync.js`; the Salesforce field is
     `Director__c`).
   - **Account Owner** (the success manager), **sales manager** and **display name** come from the
     `clients` rows `cid_<15-char id>`, written by the Salesforce book sync (`api/_sf-books.js` →
     `clients.data.account_owner` / `sales_manager`).
   - `bookIndex` maps each success manager to the VP most of their accounts roll up to.
5. **Placing each meeting** (`accountPlaceOf`; *the roll-up comes from the account, never the manager
   chain*, since 2026-11-07):
   - **Which account:** `pickAccount` chooses among the meeting's `account_ids`. It prefers one whose
     Success Lead is a success VP, then one with an owner, then the one whose name shares the most
     words with the meeting's client name.
   - **VP** = the account's Success Lead, if it is one of `SUCCESS_VPS` (`Eric Watkins`, `Kyle Bryan`,
     `Andrew Wittmaier`). Otherwise it comes from the account's sales manager's floor
     (`SALES_TO_SUCCESS_VP`: `ian` → Eric Watkins, `elliott` → Kyle Bryan, `andrew` → Andrew Wittmaier;
     the floors are `VP_TEAMS` in `api/_adoption-report.js`). Failing that, it comes from the book of
     the manager or the AM (`bookIndex`). If none of these works, the meeting shows under **"No VP on
     the account"**; the code never guesses.
   - **Manager** = the account's **Account Owner**. If the account names none, it is the AM, provided
     the AM owns a book. "Captain Abstrakt" is a placeholder name and is never treated as a person.
   - **Account manager** = whoever ran the call (`am_name`), looked up in the org chart. If the name
     isn't found there, the row is `found: false` and the page shows a "not in Salesforce" chip.
   - **The client name shown** is the Salesforce account's name.
6. **The light row** (`compactRow`): `{id, at, day, account, type, scored, score, card: "1011…"
   (10 bits), bonus, save, pss, pssScale, sent, churn: [keys that fired], note, am, amId, mgrId,
   mgrName, mgrTitle, vpId, vpName, vpTitle, found, …}`. **A transcript never leaves the server.**
7. **Non-leaders** only get rows where they are the AM (matched by org id or normalized name).
8. **Defaults** (`fitDefaults`): a leader's first visit opens on their own place: their VP group, or
   their own team if they are a success manager. This only happens **if the rows include that
   place**. Someone above every VP (the COO, for example) opens on everything.
9. **Response:** `{ setup, leader, window, rows, viewer, defaults, org: {source, at, people,
   liveError, accounts, accountsError}, status (sync_state gong:mrm), costPerMeeting, admin }`.
   If the table is missing, the response is `{ setup: false }` and the page says it isn't switched on.

**Other actions**

- `mrmMeeting {id}`: the full `mrm_scores` row, the meeting's metadata (title, host, contact, length,
  Gong url, with **no lines**) and its placement. A non-leader can only open meetings they ran
  (otherwise 403).
- `mrmRun {ids?}`: **admin only, and paid.** It runs `scoreBacklog` with a 45 s deadline. With `ids`,
  it rescores up to 20 named meetings. `npm run probe` refuses it.

## 5. In the browser: fetch once, fold locally

`js/views/mrm.js`:

- The server is read **once per window**. Every VP or manager choice, search, sort and row expansion
  re-folds the rows already in the browser (`mrmFold`) and redraws, with no second read. Changing the
  window fetches again.
- The view state (`window, vp, mgr, am, q, sort, open, meeting`) is saved in `sessionStorage` under
  `ess:mrmView`, so a refresh lands where the reader left off. `normView` cleans it up.
- `fitView` drops any filter the current rows don't contain (for example, a VP with no MRMs in the new
  window), so the page never shows "Every VP" over an empty, still-filtered list.
- Opening a meeting calls `mrmMeeting` once, and the result is cached for the visit.

`mrmFold(rows, {vp, mgr, am, q, sort})` returns:

| Field | What it is |
| --- | --- |
| `totals` | `statOf` over the **scored** rows that pass the filters, plus `read` (every row in view) and `types` (counts by call type) |
| `items` | The 10 items, each with `hit`, `of` (= the number of MRMs) and `pct` |
| `vps` | VP → `mgrs` → `ams`, each with a `stat` |
| `ams` | The flat AM list in the chosen sort, each with its meeting ids |
| `atRisk` | **Every row in view (MRM or not)** with ≥1 churn signal, the most signals first |
| `meetings` | The scored rows, newest first (these feed the CSV) |
| `options` | The picker lists, built from every scored row so a selected option never disappears |

`statOf(rows)` counts **scored rows only**:

- `n` = the number of MRMs
- `avg` = **the mean of the meetings' scores** (one decimal place). It is never an average of
  people's averages.
- `pct` = `round(sum of scores / (n × 10) × 100)`, the share of the standard met
- `hits[item]` = how many MRMs got that item
- `pssAsked` = how many MRMs got item 4
- `pss5` = the **average** of the answers on the 1–5 scale
- `pss3` = **counts** of 3/2/1 answers on the 1–3 renewal scale. The two scales are never merged into
  one number.
- `bonus`, `save` = MRMs with each flag
- `atRisk` = MRMs with **at least one** churn flag
- `accounts` = distinct client names
- `last` = the latest meeting day

Sorts (`SORTS`): `low` (lowest average first, the default), `high`, `most` (the most MRMs), `az`.

## 6. Every number on the screen

The worked examples use the screenshot (189 MRMs, Eric Watkins's org).

### 6.1 The six tiles (`tilesHtml`)

| Tile | Formula | Example |
| --- | --- | --- |
| **MRMs scored** | `totals.n`; the subline is `totals.accounts` distinct clients | 189 · 164 clients |
| **Average score** | `totals.avg` /10; the subline is `totals.pct`% of the standard and `totals.bonus` "above it" (MRMs that earned the **bonus**, **not** MRMs above the average). The tile colour comes from `scoreTone(pct)`. | 6.3/10 · 63% · 67 above it |
| **Asked the PSS** | `pssAsked / n` (item 4's hit rate) | 67% · 126 of 189 |
| **Partnership score** | `pss5.avg` over the answers given on the 1–5 scale; any 1–3 answers are added in words ("2 renewing · 1 cancelling") | 3.9/5 · 123 answers on 1–5 |
| **Churn signals** | `atRisk` = **MRMs with ≥1 churn flag** (not the total number of flags); the subline is that as a % of MRMs | 72 · on 38% of MRMs |
| **Renewal / save talks** | `save` = MRMs the model flagged `renewalSave`, and their % | 36 · 19% |

### 6.2 "The standard, item by item" (`itemsHtml`)

For each item: `hit / of` and `pct = round(hit / n × 100)`. The bar width is `pct`%, and hovering
shows the item's definition (`CARD_ITEMS[].what`). **Note:** `items[].n` is the item's own number
(1–10). The count it is over is `of`. Don't swap them.

| # | key | Label |
| --- | --- | --- |
| 1 | `rapportBuilt` | Built rapport |
| 2 | `setAgenda` | Set the agenda |
| 3 | `lastActionItems` | Reviewed last month's action items |
| 4 | `pss` | Asked the PSS |
| 5 | `whatsNew` | Asked what's new |
| 6 | `ourPipeline` | Shared our pipeline |
| 7 | `theirPipeline` | Walked their pipeline |
| 8 | `referralsUpsells` | Asked for a referral / upsell |
| 9 | `recapActionItems` | Recapped action items |
| 10 | `confirmNextMeeting` | Confirmed the next meeting |

**Colours (one rule for every surface, in `mrm-fold.js`):**

- `scoreTone(pct)`: **≥ 80 green**, **≥ 60 amber**, **< 60 red**. Average-score chips use the
  meetings' `pct`, so 6.8 → 68% → amber and 8.2 → green.
- `pss5Tone(avg)`: **≥ 4 green**, **≥ 3 amber**, **< 3 red**.

### 6.3 The VP roll-up (`vpRollupHtml`, leaders only)

- **With no VP picked:** "By VP", one row per VP. Click a row to pick that VP.
- **With a VP picked:** "**<VP>'s org, by manager**". The subtitle is the VP's Salesforce title
  ("General Manager"). There is one row per success manager, and the grey text under each name is the
  manager's Salesforce title. Click a row to filter to that manager.

| Column | Formula |
| --- | --- |
| MRMs | `stat.n` |
| Avg score | `stat.avg`, coloured by `scoreTone(stat.pct)` |
| Asked PSS | `pssAsked / n` |
| PSS | `pss5.avg` /5 (coloured by `pss5Tone`), plus the 1–3 answers in words; "none given" if there are neither |
| Churn | MRMs with ≥1 churn flag (shown red when > 0, "—" when 0) |
| AMs | The number of distinct account managers under that manager (or under that VP, in the by-VP view) |

`NO_MGR` shows as "Reports straight to the VP"; `NO_VP` shows as "No VP on the account".

### 6.4 Account managers (`amTableHtml`)

- The AMs are grouped **VP → manager**, sorted within each group by the chosen sort. With A–Z
  sorting, or with a manager or AM picked, it becomes one flat list.
- The columns match the roll-up, plus **"The ten"**: 10 coloured squares, one per item, showing that
  AM's hit rate.
- **Opening an AM** shows "Missed most" (their 3 weakest items) and their meetings. Each meeting shows
  its date, client, `renewal / save` and `+ bonus` chips, the score, ✓/✗ for each item, the PSS, and
  any churn chips and coaching note.
- **Opening a meeting** (`meetingDetailHtml`, via `mrmMeeting`) shows the call type, length, who led
  it, the vibe, sentiment, summary, "Biggest miss" (the coaching note), the full card, churn signals,
  issues, wins and signals, plus **📼 Open the tape** → `#/success?meeting=<id>`. It never shows the
  transcript.

### 6.5 Clients voicing churn signals (`atRiskHtml`)

This panel lists **every call read in the current filter, MRM or not**, with at least one churn flag:
the client, day, AM and their manager, call type, signal chips, PSS and a tape link. It shows 12 rows
until you click "Show all". *This is why its count can be higher than the Churn tile, which counts
scored MRMs only.*

The churn keys (the model sets one only when **the client** says it):

| Key | Label |
| --- | --- |
| `roiPressure` | ROI pressure |
| `valueNotThere` | Not seeing the value |
| `budgetPressure` | Budget pressure |
| `consideringAlternatives` | Considering alternatives |
| `leadQualityComplaints` | Lead quality complaints |
| `statedIntentToLeave` | Stated intent to leave |

### 6.6 The rest

- **"Also read and not scored"** (`typesHtml`): counts by call type for the rows that weren't MRMs
  (kickoff, progress / save call, wrap-up, portal demo, inbound / SEO, other, or couldn't be read).
- **Status line** (`statusHtml`): the last run time and the number still to read (from `sync_state`
  `gong:mrm`), "paused on a service error" if that happened, and where the org chart came from
  (Salesforce plus its date, or the roster). **Admins** also see **Score now**, which shows a confirm
  dialog with the ~5¢ cost and then calls `mrmRun`.
- **CSV** (`mrmCsv`): one row per MRM in view. Columns: date, client, AM, manager, VP, score, Y/N for
  each of the 10 items, bonus, renewal/save, PSS, PSS scale, sentiment, churn signals, biggest miss,
  meeting id. It starts with a UTF-8 BOM, and cells that start with `= + - @` get an apostrophe in front
  so a spreadsheet won't run them as formulas.

## 7. Rules that must not break

These are pinned by the tests or by the admin's rulings in the kb:

1. **The score is the 10 items, each worth one point (all or nothing).** The bonus is extra and is
   never part of the 10.
2. **A group's average is the mean of its meetings' scores**, never an average of people's averages.
3. **The two PSS scales are never merged.** The 1–5 answers are averaged; the 1–3 answers are counted.
4. **The prompt is the admin's, word for word.** If you change it, bump `MRM.V`. That triggers a
   **paid rescore of every meeting**, so get the admin's OK first. Fix a wrong decision in code
   (`cleanScore`, `whoRan`, `accountPlaceOf`) with a test, never by adding another prompt rule.
5. **The roll-up comes from the account** (Success Lead → VP, Account Owner → manager). Never use the
   AM's Salesforce manager chain. `placeOf` is still exported and tested, but the report no longer
   uses it.
6. **No transcript reaches the browser.** The report sends light columns; a meeting opens to its score
   and a link to the tape.
7. **`mrm-fold.js` is shared** by the server and the page. Keep labels and counting there.
8. **A default or a kept filter must be a place the rows actually contain** (`fitDefaults`,
   `fitView`).
9. **Paged reads are ordered on a unique key**, and RLS stays on `mrm_scores`.
10. "Score now", a rescore and any production data write **need the admin's word** (see `CLAUDE.md`).

## 8. Quirks worth knowing

Found while writing this guide. None of these is changed here.

- **The SQL file's header comment is out of date.** It says the AM, manager and VP "are read off the
  Salesforce manager chain". Since 2026-11-07 the **account** decides (§4.5). Its `am_via` comment
  also lists `org`; the code writes `exact | nickname | first | host | stated | none`.
- **The Churn tile and the churn panel count different things:** scored MRMs only for the tile, every
  call read for the panel. This is intentional and the panel's subtitle says so, but people ask about
  it.
- **`vpGuess` is always `false` in `accountPlaceOf`,** so the "(top of chain)" and "No VP title …"
  wording on the page is leftover from the manager-chain version and never shows now.
- **`SALES_TO_SUCCESS_VP.ian` → Eric Watkins.** The `ian` floor in `VP_TEAMS` has been Will Osburn's
  since 2026-12-01; the key stayed the same. Check with the admin that sales floor's accounts should
  still fall back to Eric when the account has no success VP as its Success Lead.
- **`mrmReport` waits for `readOrg` to finish before starting `readAccounts`,** although neither
  needs the other. The house rule is to run independent reads together (`Promise.all`).
- **`readAccounts` pages every month's row in `ccm_accounts`** just to keep the newest per account.
  That read grows every month. The 5-minute cache softens it.
- **A stale org snapshot (> 36 h) triggers a live Salesforce users read during a page load.** It
  fails safe: the page keeps the saved snapshot and reports `liveError`.

## 9. Checking a change

- `npm test` runs the whole suite. To run just the MRM files:

  ```bash
  node --test test/mrm-report.test.js test/mrm-view.test.js test/mrm-run.test.js test/mrm-account.test.js
  ```

  What each file pins:
  - `mrm-report.test.js`: the prompt, the transcript cut, which meetings get read, `cleanScore`,
    `whoRan`, the org-chart lookups (including the old `placeOf`), `statOf`, `mrmFold`, sorts and
    windows
  - `mrm-run.test.js`: the run and the report over a fake database (read once, newest first; service
    errors vs real failures; the lock; who sees what; leaders' defaults)
  - `mrm-account.test.js`: account placement (`accountIdsOf`, Success Lead → VP, `pickAccount`, the
    book fallback; Jeff Winters never holds an MRM)
  - `mrm-view.test.js`: the page HTML and escaping, the item numbers, PSS words, the non-leader view,
    the CSV, `fitView` and `normView`, and the wiring (route, Labs door, action, View as, probe, cron,
    SQL, CSS)
- Load `api/training.js` before any push. One broken import takes down every action, sign-in
  included.
- For UI changes, walk `#/mrm` in Chromium at **1366** and **390** wide. There should be no sideways
  scroll and no page errors. On a phone, an opened row is pinned to the table's visible width
  (`.mrm-tablewrap` + sticky `.mrm-det`).
- `npm run probe` can call `mrmReport` on the live app. It refuses `mrmRun`.
