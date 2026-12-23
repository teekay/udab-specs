---
kind: spec
status: in-progress
area: appointment-emails
updated: 2026-12-23
repos: [udab-server, udab-client]
summary: "Hub MRM tab: reporting roll-up. Follow-up built: no restriction, tab opens on the viewer's account role."
---

# Account Management Hub — MRM reporting and views by role

Client ask (Anna, 2026-12-21): "Next action: Reporting/Specific views by role.
This is a starting point, it's likely the roles in here will be different than
the roles we have in abstrakt intelligence. When you get to that, let me know,
and I can outline which ones need the view."

"In here" is Engage's scorecard, described in
[engage-mrm-scorecard-handoff.md](engage-mrm-scorecard-handoff.md). This spec
builds on [hub-mrm-tab.md](hub-mrm-tab.md) and reverses two of its decisions:
"one permission shows everything" and "VP roll-up, person tables, floor tiles
and CSV are out of scope".

Decided by Tomas 2026-12-21: build every panel, and mirror Engage's visibility
rule for now.

Built 2026-12-21 on `mrm_reporting`; merged to master 2026-12-22 (udab-server
#973, udab-client #455).

## As built

- Permission `All MRMs` (`VIEW_ALL_ACCOUNT_MRMS`), in the role editor's
  Account Management Hub group. Superadmins have it.
- `GET /account-mrms/report`: totals, items, roll-up, people, churn list,
  not-scored counts. `GET /account-mrms/report/meetings?am_id=` (`none` for
  unmatched runners) and `GET /account-mrms/report/export` (CSV). All take the
  account list's filters; `state` is ignored.
- `GET /account-mrms/filters` also returns `viewer`: `whole_floor`,
  `has_salesforce_user`, and the default Success Lead / Account Owner ids.
  The client applies the defaults; the server narrows nothing by itself.
- Scoping lives in `Viewer` (`app/services/account_mrms.py`) and is applied
  to every route. Counting lives in `app/services/account_mrm_report.py`; the
  client only words and colours it.
- Client: "Accounts | Reporting" switch inside the MRM tab
  (`AccountMrmReport.vue`). Each view reloads when next shown after a filter
  change. A roll-up row sets the Success Lead or Owner filter.
- The default opening place is taken from the Hub's accounts, not from the
  rows in range (Engage checks the rows).
- A whole-floor viewer who is neither a lead nor an owner opens on everything.


## What Engage does (handoff §1, §4, §6)

- Leaders (`manager`, `trainer`, `admin`, `success`; a VP reads as admin) see
  every meeting. Everyone else sees only the meetings they ran.
- A leader's first visit opens on their own VP group or their own team.
- The page rolls scores up VP → success manager → account manager, placed
  from the account: Success Lead → VP, Account Owner → manager, whoever ran
  the call → AM.
- Panels: six tiles, item-by-item hit rates, the VP roll-up, the AM table,
  clients voicing churn signals, CSV.

## Proposal

### Who sees what

Engage's rule, mirrored (Tomas 2026-12-21):

| The user | Sees |
|---|---|
| Holds a new whole-floor permission | Everything |
| Anyone else with `MRM` | Only meetings they ran (`sp_gong_mrm_score.am_sf_user_id`) |

Being an account's Success Lead or Account Owner grants nothing by itself;
in Engage managers and VPs are leaders, so here they get the whole-floor
permission.

- Anna's role mapping is "which roles get the whole-floor permission", set in
  the role editor at deploy. It does not block development.
- The user is matched on `sp_user.sfdc_id`, compared on the first 15
  characters, case-sensitive (22 users hold a 15-character id).
- A user with no Salesforce id and no whole-floor permission sees an empty
  tab with a line saying why.
- Meetings whose runner was not matched (`am_sf_user_id` NULL) are visible to
  whole-floor users only.
- Scoping is applied on the server to every `/account-mrms` route, including
  `GET /meetings/{id}` (404 for a meeting the user did not run).
- Without the whole-floor permission: no Success Lead or Account Owner
  pickers and no roll-up table, as in Engage. The account list shows only
  accounts with a meeting the user ran.
- Default view for a whole-floor user, as in Engage: a Success Lead opens on
  their own group, an Account Owner on their own team, and only if the rows
  in range include that place. Anyone else opens on everything. This presets
  the existing Success Lead / Account Owner filter; the user can clear it.

### Roll-up

Three levels, grouped by ids already on the account and the meeting:

1. Success Lead: `Director__c`, whoever that is. No hardcoded VP list.
2. Account Owner: `OwnerId`.
3. Account manager: `am_sf_user_id`.

- Missing values get their own group ("No Success Lead", "No Account Owner",
  "Runner not matched"); nothing is guessed. "Captain Abstrakt" is a
  placeholder owner and is shown as "No Account Owner".
- **A meeting counts once in any group.** A meeting linked to accounts under
  two owners counts once for each owner and once in the total above them.
  Engage instead picks one account per meeting; ours follows the tab's
  existing rule that a meeting belongs to every linked account.
- A group's average is the mean of its meetings' scores, never an average of
  people's averages. The 1-5 PSS answers are averaged; the 1-3 answers are
  counted. The two are never merged.
- The existing filters (date range, account, Account Owner, Success Lead,
  search) apply to the reporting view as they do to the account list.

### Panels

All six (Tomas 2026-12-21: everything we can build). Build order:

1. Totals: MRMs scored, average score and share of the standard met, asked
   the PSS, partnership score, MRMs with a churn signal, renewal / save talks.
2. The standard item by item: hit rate for each of the ten.
3. Roll-up table: Success Lead → Account Owner, with MRMs, average, asked
   PSS, PSS, churn, number of AMs. Whole-floor users only.
4. Account manager table: the same columns plus the ten items per person,
   opening to that person's meetings.
5. Clients voicing churn signals: every call read in view with at least one
   signal, MRM or not, as in Engage. Its count can therefore exceed the
   churn total in panel 1, which counts scored MRMs only.
6. CSV of the scored MRMs in view.

Placement: a second view inside the MRM tab ("Accounts" | "Reporting"), same
filter bar.

### Server

- No migration. Everything is computed from `sp_gong_mrm_score`,
  `sp_gong_mrm_score_account`, `sf_account` and `sf_user`. Item hit rates are
  sums over the `card` JSON; at about 75 scored MRMs a week this stays small.
- One new permission constant, added to the Account Management Hub group in
  the role editor.
- New route(s) under `/account-mrms` for the reporting view; exact shape at
  build time.

### Not in this spec

- Backfill before 2026-11-01. Engage's page reaches back to July; ours starts
  at `SCOPE_START`. `gong-mrm-score --since/--until` can fill it later, at
  roughly $0.05 a meeting (estimate: about $30 a month of history).
- Engage's "Score now" button and per-user "View as".
- Using `sf_user.ManagerId`. It is populated (see below) but Engage dropped
  the manager chain in favour of the account on 2026-11-07, and so do we.

## Numbers (PROD read replica, 2026-12-21)

Accounts: Pipeline Client, Status Active. Meetings: `sp_gong_mrm_score`.

**Accounts (967)**

| Field | Filled | Distinct people |
|---|---|---|
| `OwnerId` | 965 | 18 |
| `Director__c` | 954 | 6 |
| `Sales_Manager_Director__c` | 954 | not counted |

Every owner and lead id resolves in `sf_user`. All are 18 characters.

Success Leads: Eric Watkins 411 (General Manager), Kyle Bryan 303 (EVP of
Partner Success, Outbound), Andrew Wittmaier 237 (Enterprise EVP of Partner
Success), none 13, and one account each for Jessica Frye, Michaela DeLane and
Sean Boudreau.

Account Owners: Rachael John 237 (Enterprise Director of Partner Success);
Madison Glad 101, Brennan Fitzpatrick 84, Jackson Wood 71, Blake Bennett 63,
Justin Grab 57, Jordan Berra 56, Cole Wegmann 54, Kaitlyn Robertson 53, Samuel
Nunnally 52, James Leisinger 35 (Directors of Partner Success, Outbound);
Lauren Hutchcraft 49, Alyssa Morris 39 (Partner Success Managers, Outbound);
Captain Abstrakt 10; none 2; one each for Sean Boudreau, Paul Heidbrier,
Daniela Camargo and Kelsey Chitwood.

**Meetings (1,096 rows, calls 2026-11-02 to 2026-12-21)**

| Status | Rows | `am_sf_user_id` set |
|---|---|---|
| Completed, scored as an MRM | 537 | 519 |
| Completed, not an MRM | 485 | 467 |
| Not applicable | 74 | 0 |

- Scored MRMs by `am_via`: exact 533 (515 with an id), host 4 (4).
- Accounts per scored MRM: one 452, two 68, three 10, four 1, five 6. So 85
  of 537 (16%) link to more than one account; 652 meeting-account pairs.
- On those 652 pairs: the runner is the Account Owner on 499, never the
  Success Lead; the runner's Salesforce manager is the Account Owner on 81
  and the Success Lead on 506; the runner is unknown on 20.
- 48 people ran a scored MRM. By Salesforce title: Director of Partner
  Success (Outbound) 10 people / 345 MRMs; Partner Account Manager (Outbound)
  28 / 99; Partner Success Manager (Outbound) 2 / 58; no title 2 / 21 (this
  row includes the 18 unmatched meetings); Partner Account Manager 2 / 4;
  Digital Success Manager 1 / 3; Recruitment Sales Executive 1 / 3;
  Enterprise Director of Partner Success 1 / 2; Enterprise Lead Development
  Manager 1 / 2.

**Logins**

- `sp_user`: 118 users; 113 have an `sfdc_id` (90 of 18 characters, 22 of 15,
  one of 4). All 112 valid ids match `sf_user` on the first 15 characters.
- With a login: 6 of 6 Success Leads, 15 of 18 Account Owners, 13 of 48
  people who ran a scored MRM (12 in role Outbound Manager, 1 SDR).
- `sf_user`: 425 active standard users, 397 with a `ManagerId`.
- Roles by user count: Outbound Manager 26, Operations Analyst 12, SDR 10,
  System Admin 9, Admin 7, Implementations 6, Trainer 5, Bionic Operations 5,
  Inbound 5, Vice President - Outbound 5, Operations Manager 4, Outbound
  Operations 3, Content 2, Executive 2, and eight roles with one or none.
  No role lists the `MRM` permission.

## Account roles as the view (Anna, 2026-12-23) — not built

Anna: "we can do it by their role in Salesforce relative to the account. For
example: VP View would include any accounts that they are the VP for on the
account page. Then do the same for: Account Owner, Success Lead."

This replaces "mirror Engage" for users without `All MRMs`: they would see
every MRM on accounts where they hold one of those three roles, plus the
meetings they ran. Not decided or built yet.

PROD read replica, 2026-12-23, 967 Active Pipeline Client accounts:

| Role on the account page | Field | Filled | Who |
|---|---|---|---|
| Account Owner | `OwnerId` | 965 | 18 people; 13 Directors / Partner Success Managers hold about 950 |
| Success Lead | `Director__c` | 954 | Eric Watkins 411, Kyle Bryan 303, Andrew Wittmaier 237, three singles |
| VP | `Vice_President__c` | 953 | William Osburn (COO) 411, Elliot Nester (General Manager) 303, Andrew Wittmaier 237, two Salesforce admins |

- **`Vice_President__c` is not a column in `sf_account`.** It exists only in
  `sf__raw` (the raw record is a JSON string inside the JSON column). It
  equals `Sales_Manager_Director__c` ("Delivery Lead"), which is mirrored, on
  951 of the 953 accounts that have it; the other two hold Salesforce admins.
- **The VP on the account is not the Success Lead.** Only Andrew Wittmaier is
  both (237 accounts). `General_Manager__c` also exists in the raw record:
  Eric Watkins 643, Elliot Nester 303.
- **"Any role" must not mean every user field.** `Current_PSR__c` holds a
  Sales Development Representative on 626 accounts (121 people) and a Partner
  Account Manager on 218. Other fields hold Partner Sales Managers
  (`Inside_Sales_Manager__c`, 963 filled), Pipeline Performance Managers
  (878), Partner Operations Analysts (964) and Implementation Managers (943).
- **Partner Account Managers are on the account only as `Current_PSR__c`.**
  On 682 scored-MRM x account pairs the runner is the Account Owner on 523,
  the Current PSR on 109 (104 meetings, all run by Partner Account Managers
  or Lead Development Managers), never the Success Lead or VP, and unknown on
  21. So "the meetings you ran" must stay, or PAMs see nothing.
- 15 scored MRMs have a matched runner who is on none of the meeting's
  accounts as Owner, Success Lead or Current PSR.

## A default view, not a restriction (Anna, 2026-12-23) — not built

Anna: "it should set that view for them, but give them the ability to exit
and view all (and then be able to apply filters). This should be similar to
how we have it functioning for talk track adherence reporting [...] For any
user that is NOT one of those roles, it would just be a 'view all' but
default to this month for dates."

- **Adherence reporting restricts nothing.** `Adherence Reporting` shows every
  call. `/call-adherence-engage/filter-options` returns a `viewer` persona
  (account owner, then sales manager with direct reports, then rep) and the
  page presets that filter under a banner with a "View all" button
  (`Adherence.vue`, `adherence_engage_reporting.viewer`).
- **Read that way, Anna asks for a preset by account role** (VP, Success
  Lead, Account Owner), and everyone with `MRM` can see every MRM.
- **The only people this treats differently from Engage are non-leaders who
  run MRMs**, in practice Partner Account Managers. Engage's leaders
  (`manager`, `trainer`, `admin`, `success`) already see everything and open
  on their own VP group or book; its only other rule is "anyone else reads
  the meetings they ran" (`api/_mrm.js`).
- PROD read replica, 2026-12-23: 45 active Salesforce users hold a Partner
  Account Manager title; 1 has an app login (role SDR). All 10 Directors and
  both Partner Success Managers who ran MRMs have one (role Outbound
  Manager). Scored MRMs by runner's title: Directors 364, Partner Account
  Managers 106, Partner Success Managers 60, others 14.

## Direction (Tomas, 2026-12-23): no silos, preset by account role — not built

Anna, same day: "in engage their views are a lot more strict. This would be
something different within AIQ." Her Loom ("Viewing Adherence Reporting by
Role Hierarchy") walks the adherence page as the model.

Planned change, as a follow-up PR on master (the build is merged and, since
#973 precedes the `p2` grader fix now running on PROD, live there):

- Remove `All MRMs` and all server-side scoping. `MRM` shows every MRM.
- Preset the filters from the viewer's role on the account, under a banner
  with "View all", as the adherence page does.

Open before development:

1. `All MRMs` is on master and PROD. PROD read replica, 2026-12-23: no
   role holds `MRM` or `All MRMs`; 4 users hold one or both as a personal
   grant. Removing the permission leaves a dead string on any of those
   users, which is harmless.
2. VP source: `Sales_Manager_Director__c` (mirrored, no migration) or a new
   `Vice_President__c` column. Either way the filter bar needs a VP filter,
   which it does not have today.
3. Order when a user holds more than one role. On PROD only Andrew Wittmaier
   does (VP and Success Lead on the same 237 accounts).
4. Whether someone who only ran MRMs (a Partner Account Manager) gets a
   "your MRMs" preset. Anna's text says no: view all.
5. Whether "View all" is remembered between visits. Adherence does not.
6. Until the follow-up ships, a user with `MRM` and not `All MRMs` sees
   only the meetings they ran.

## Role presets, as built (2026-12-23) — PRs open: udab-server #980, udab-client #459

Branch `mrm_role_presets` in udab-server and udab-client, three commits each,
to go out as one PR per repo and one deploy (Tomas).

1. **Remove `All MRMs`.** `MRM` shows every meeting. All server-side scoping
   is gone, with the "MRMs you ran" notice and the missing-Salesforce-id
   warning.
2. **VP filter.** `vp_ids` on every `/account-mrms` route and a `vps` list in
   `/filters`. The VP is `sf_account.Sales_Manager_Director__c` (Tomas: fine
   as an approximation; may change later).
3. **Open on the viewer's role.** `/filters` returns
   `viewer: {role, sf_user_id}`, where role is the narrowest the viewer holds
   on a Hub account: `account_owner`, then `success_lead`, then `vp`. The
   client sets that one filter and shows a banner ("Showing the accounts you
   own" and so on) with "View all", which clears it. The banner shows only
   while that filter holds exactly the viewer. Nothing is remembered between
   visits.

- Anyone else opens on everything, this month. Partner Account Managers get
  no preset (Tomas: Anna did not mention them).
- Clear filters also drops the preset.
- A local database has no `Sales_Manager_Director__c` values, so the VP list
  is empty there; PROD has 954 of 967.

## Before deploy

- Create logins, with a correct `sfdc_id`, for the people who run MRMs and
  have none (35 of 48 today).
- Assign `MRM` and the whole-floor permission per Anna's mapping.

## Open

1. **Anna:** confirm the role mapping below. Needed at deploy, not before.

   Engage's own rule (`api/_mrm.js` and `test/mrm-run.test.js` in
   `mrm-scoring-source.zip`): roles `manager`, `trainer`, `admin` and
   `success` read the whole floor. A VP is `admin` and opens on their group;
   a success manager (the test uses Jordan Berra, a Director of Partner
   Success) is `success` and opens on their team; a `pam` (Partner Account
   Manager) reads only the meetings they ran. There is no "my group only"
   level, so VPs and directors can see each other's numbers.

   Proposed mapping: `All MRMs` for VPs, Directors of Partner Success,
   Partner Success Managers, trainers and admins; `MRM` alone for Partner
   Account Managers.
2. The whole-floor permission is named `All MRMs`; rename before it is assigned if Anna prefers another.
3. The count-once rule in Roll-up is ours, not Engage's (Engage picks one
   account per meeting). Not covered by the 2026-12-21 decisions.
