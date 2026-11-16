---
kind: spec
status: in-progress
area: appointment-emails
updated: 2026-10-26
repos: [udab-server, udab-client]
summary: "Several AIQ users score one call: one Salesmanship card per scorer, all cards in the flyout and the column, no average."
---

# Account Management Hub — several Salesmanship scorers per call

Status: IN PROGRESS 2026-10-26 — built on `allow-multiple-salesmanship-scorers` in
both repos, unmerged, awaiting Tomas's review. Follows
[salesmanship-scorecard.md](salesmanship-scorecard.md) (merged: udab-server
#807, udab-client #362; closing on submit #839).

Client ask (Anna, 2026-10-22 feedback doc, deferred by Tomas to its own
PR): several people score the same call and all scores must show. Who may
score (Anna, 2026-10-26): anyone holding the existing "Submit
Salesmanship Scorecard" permission; no permission change. Tomas (2026-10-26):
anyone with an AIQ role may submit; the form still writes to Salesforce
as today; the flyout lists the cards in a table; 1–3 scorers per call at
most, so no paging or filtering of the list.

## What changes and what does not

- **No migration.** `sf_quality_scorecard` already holds any number of
  cards per call; the single-card rule lived only in the write path
  (patch whatever card the call had) and the read path (`MAX(id)` per
  call). The `(Record_Type_Developer_Name__c, Call_ID__c)` index serves
  the per-call list.
- **Scorer identity is `Completed_By1__c`**, set to the uDab user's
  `sp_user.sfdc_id` (already required: 409 without one; Tomas 2026-10-26:
  every AIQ user has one). `CreatedById` is the integration user and
  cannot tell scorers apart. **Ids match on the first 15 characters**
  (`same_sf_user`): PROD on 2026-10-27 had 22 of the 25 permission
  holders (role Outbound Manager) with the 15-character id in `sp_user`,
  one with an empty one, two with 18; Salesforce returns 18 on every
  card (3,363 of 3,363 Salesmanship and 5-star cards). An exact match
  would have made those 22 users unable to edit their own card. A card filled directly in Salesforce shows
  with whatever `Completed_By1__c` it carries ("Unknown scorer" when
  blank) and is editable by nobody in the Hub.
- **Salesforce side, for Anna:** the trigger still writes one card id
  into `Task.Salesmanship_Scorecard_ID__c`; with several cards it points
  at the last one inserted. The Hub never reads it. Reports on
  `Quality_Scorecard__c` by `Call_ID__c` see every card.
  `Salesmanship_Score__c` stays per card; Salesforce has no per-call
  average unless the client builds a rollup.

## Decisions (Tomas, 2026-10-26)

- **One card per (call, scorer).** Submit patches the current user's own
  card on this call when one exists (the newest, should Salesforce hold
  two), else creates. A user never patches someone else's card.
- **No average.** With 1–3 scorers an average invents precision nobody
  acts on (Tomas, 2026-10-26; an average was built first and taken out).
  The column shows one badge per card; the sort takes the call's highest
  score; the 0–5 filter matches a call where any scorer gave that score
  (the original filter); `scored` / `none` unchanged.
- **Edit only your own card.** `Completed_By1__c` means "this person's
  assessment".

## Server (`udab-server`)

Item field `salesmanship` keeps its name and stays `null` when the call
has no card; otherwise:

```
{ count,
  cards: [ { sf_id, points, max_points, score_pct, criteria[5], feedback,
             scorer: {sf_id, name} | null, mine: bool,
             created_at, last_modified_at } … ] }   # oldest first
```

- `app/services/appointment_calls.py`: `_base_select` carries
  `SfTask.Call_ID__c` instead of the newest-card id subquery (one fewer
  correlated subquery per page row); `_salesmanship_cards_by_call` loads
  the page's cards in one query over the `(type, Call_ID__c)` index with
  an outer join on `sf_user` for the scorer's name; `_salesmanship_payload`
  builds a card, `_salesmanship_summary` the list. Sort `salesmanship` =
  `MAX(points)` correlated scalar subquery; filter `n` = `EXISTS` a card
  with `n` points. `list_calls` / `get_call` take
  `viewer_sfdc_id` so `mine` is computed server-side (the JWT carries no
  `sfdc_id`, so the client cannot tell its own card apart);
  `viewer_sfdc_id(db, user_id)` resolves it for the routes.
- `app/services/salesmanship_scorecard.py`: the existing-card lookup is
  the viewer's own card (`mine`) in the call's list.
- Schemas: `AppointmentCallSalesmanshipCard` (per card, `scorer`, `mine`;
  `completed_by_sf_id` dropped) and `AppointmentCallSalesmanship`
  (`count`, `cards`).
- Tests (`tests/test_appointment_calls.py`): two cards on one call → list
  oldest first with scorer names, `mine` on the viewer's, the count; a
  points filter matches either card, the sort takes the higher; a second
  scorer creates a second card and the first scorer's edit patches their
  own; the refusals unchanged.

## Client (`udab-client`)

- Column cell: one badge per card (`4 / 5` `3 / 5`), each coloured by its
  points; tooltip lists each scorer's points, or the five criteria when
  there is one card.
- `AppointmentCallSalesmanship.vue`: the read state is a table, one row
  per card (scorer, date, five marks, points) with the feedback under the
  row; "Edit" on the viewer's own row only; "Add your scorecard" when the
  viewer holds the permission and has no card yet. The form, payload and
  `saved` flow are unchanged; an edit pre-fills from the viewer's card.
- Tests: component, flyout section, page cell, constants.

## PROD probe (2026-10-27, reader, read-only)

Salesmanship cards on PROD: 2 in all (2026-10-15 and 2026-10-21), one by
a "Test Account" Salesforce user, one made by hand in Salesforce with no
`Call_ID__c` and no `Completed_By1__c` (invisible to the Hub). No call
carries two cards, no scorer scored twice. Query shapes: group
`sf_quality_scorecard` by `Call_ID__c` (and by `Completed_By1__c`) under
`Record_Type_Developer_Name__c = 'Salesmanship_Scorecard'`; `sp_user ⋈
sp_role` on `JSON_CONTAINS(permissions, '"Submit Salesmanship
Scorecard"')` grouped by `LENGTH(sfdc_id)`.

## Verified against the `qafull` sandbox (2026-10-27)

Local stack pointed at the sandbox, the 2026-10-08 task
`00TU900000LpW9pMAF` (Lallier Construction, call `C-72665894`), two local
users through the API: A = local user 1 (18-character id
`0054w00000AzJm7AAF`, owner of the 2026-10-08 card `a11U900000AURujIAH`),
B = local user 6 (`qa.scorer2@local.test`, the 15-character id
`005G00000084Gww` of sandbox user Aaron Graue).

1. A's submit patched A's existing card (4 of 5, Status Closed,
   `Completed_Date__c` today), no second card.
2. B's submit created `a11U900000AkrErIAJ` (3 of 5); Salesforce stored
   `Completed_By1__c` as the 18-character `005G00000084GwwIAE`.
3. B's second submit patched B's own card (4 of 5); A's untouched. The
   15-character id matched through `same_sf_user`.
4. The detail endpoint lists both cards oldest first; `mine` is true on
   A's card for A and on B's for B. A's scorer name resolves ("Anna
   Crews" locally, since the local admin carries her id); B's is `null`
   because the local user mirror has no row for that sandbox user.
5. The Task: `Salesmanship_Scorecard_ID__c` = B's card (the last one
   inserted), `Abstrakt_Scorecard_ID__c` unchanged. Tell Anna.

Both test cards were left in the sandbox. ≈ 4 s per write.

## Not done

- No local seed: the single-card seed the first spec mentions never
  landed in `scripts/local`, so this one adds none either. Local
  verification uses the sandbox round-trip as before.
- Deleting a card: not asked, no path.
