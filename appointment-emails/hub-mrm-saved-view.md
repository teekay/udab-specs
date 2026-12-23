---
kind: spec
status: draft
area: appointment-emails
updated: 2026-12-23
repos: [udab-client]
summary: "Hub MRM tab: remember each user's filters and view, as the call tabs do. Draft; ask Anna first."
---

# Account Management Hub — MRM tab remembers the last view

Raised by Tomas 2026-12-23 while reviewing the role presets
([hub-mrm-reporting.md](hub-mrm-reporting.md), PRs udab-server #980 and
udab-client #459). Not approved; a follow-up to those PRs, not part of them.

## Why

The Hub's call tabs (Appointments, Pitches) restore each user's filters,
sort, page size and hidden columns from `/view-preferences/appointment-calls`.
The MRM tab keeps its state in memory only, so every load resets it to "This
month" plus the role preset, including after the user clicked "View all".

Nobody decided this. The first MRM tab (2026-12-07) was built without it, and
the role presets copied the adherence page, which also remembers nothing.

## Proposal

- Save the MRM tab's state per user under its own page key
  (`account-mrms`) in the existing view-preferences store. The store takes
  any page key and an opaque JSON blob up to 16 KB, so there is no server
  change and no migration.
- **A saved view always wins. The role preset applies only when nothing is
  saved yet.** So "View all" sticks, and so does any narrower choice.
- Saved: the filters (account, owner, Success Lead, VP, MRM state, search),
  the account list's sort and page size, and which view is open (Accounts or
  Reporting).
- Date range as on the call tabs: a named period is saved by name, so "This
  month" rolls forward; explicit dates are saved only for a hand-picked range.
- "Clear filters" returns to the page's default for that person: the role
  preset if they hold a role, otherwise everything.
- Saved ids that no longer exist in the filter lists are dropped on load, as
  the call tabs do.

## Cases

| Situation | Opens on |
|---|---|
| First visit, holds an account role | The role preset, with the banner |
| Clicked "View all", comes back | Everything; no banner |
| Narrowed to something else, comes back | The saved filters |
| Has a saved view, then gains or changes a role | The saved view |
| Clicks "Clear filters" | The role preset again, or everything if no role |

## Open

1. **Anna:** should "View all" stick between visits, or should the tab
   reopen on the person's own accounts every time? Her 2026-12-23 message
   ("it should set that view for them, but give them the ability to exit and
   view all") fits either; the adherence page she pointed at reopens on the
   preset every time. To ask the week of 2026-12-28.
2. Whether the adherence page should get the same treatment, for
   consistency. Out of scope here.
3. Whether the open view (Accounts or Reporting) is worth saving.
