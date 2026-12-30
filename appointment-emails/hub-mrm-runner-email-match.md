---
kind: spec
status: draft
area: appointment-emails
updated: 2026-12-30
repos: [udab-server]
summary: "MRM scorer: when Gong links no Salesforce user to the meeting's runner, match the runner by email. Draft."
---

# MRM tab — match the runner to Salesforce by email

Raised by Anna's question on 2026-12-30: "what does runner not matched
indicate". Not approved. A new PR, udab-server only.

## Problem

The reporting view's "By who ran the meeting" table groups MRMs by
`sp_gong_mrm_score.am_sf_user_id`. Rows where it is NULL fall under one
"Runner not matched" row, so those people get no row, average or
"missed most" list of their own, and are missing from the roll-up's AM count.

The id has a single source: the Salesforce User that **Gong** attached to the
matched participant on that call (`gong_call_sf_object`, `object_type =
'User'`, by `gong_call_party_id`). The scorer never looks the person up in
`sf_user` itself.

PROD read replica, 2026-12-30:

- 19 of 580 scored MRMs have no runner id; so do 21 of 503 calls read and set
  aside. 40 rows in all.
- All 19 scored ones matched a named internal participant (`am_via =
  exact`). Gong recorded that participant's email on 19 of 19, and the email
  matches a Salesforce user on 19 of 19. Gong attached a Salesforce record to
  the participant on 0 of 19.
- On 16 of the 19 the participant is not a Gong user (no `gong_user_id`):
  they joined as an invitee, and Gong does not link a non-user to Salesforce.
  The other 3 are one person who is a Gong user and still has no link.
- Eight people: Paul Koerner 4, CeCe Modglin 3, Ena Taylor 3, Sarah Ernst 3,
  Calvin Horne 2, Chris Fernandez 2, Todd Merlotti 1, Jack Rohde 1. Six are
  Partner Account Managers.

## Proposal

### New meetings

In `prepare()` (`app/services/gong_mrm_score.py`), after reading Gong's own
links, fill the gaps: for each internal participant with an email and no
Gong link, look the email up in `sf_user`.

- Match on the email, case-insensitive, among **active standard** users
  (`IsActive = 1`, `UserType = 'Standard'`).
- One match: use it. Several: use the one whose `Username` equals the email,
  if there is exactly one; otherwise leave the participant unlinked, as
  today. See "Why emails are not unique" below.
- Gong's own link always wins when present.
- No matching by name. Every known case resolves by email, and names
  collide.
- One query per meeting, on the existing `ix_sf_user_email` index.

Nothing else changes: `who_ran` still decides who ran the meeting, and
`am_via` still records how the name was matched.

### Meetings already scored

A one-off pass over completed rows with `am_sf_user_id IS NULL`: find the
participant whose name is `am_name` on that call, apply the same email rule,
and set the id. No model call, so no cost. 40 rows today.

Two ways to run it:

- **A flag on the existing job (recommended):** `gong-mrm-score
  --relink-runners`, run once after deploy. No migration; it can be run again
  later if more gaps appear.
- **A data migration.** Runs itself on deploy, but puts a data fix in the
  migration history. Needs Tomas's go-ahead first.

### Client

No change. The "Runner not matched" row shrinks or disappears as rows gain an
id.

## Why emails are not unique

Salesforce requires a unique `Username`, not a unique `Email`. PROD read
replica, 2026-12-30: `sf_user` holds 11,124 users, of which 7,797 are client
portal logins (`PowerPartner`) and 428 are active staff (`Standard`). 509
email addresses belong to more than one user:

- **421 are client portal logins only.** One client contact with several
  portal users. Never staff; the active-standard filter excludes them.
- **About 80 pair a staff user with an inactive duplicate or a portal
  login** of the same person.
- **7 are shared among active staff users**, and none is two people sharing a
  mailbox. Five are a person plus a service account that uses their address
  for notifications: Alyssa Stevenson + "Inbound Business User", Eric Watkins
  + "Retention User", Lindsey Morales + "Engage Integration User", Nicholas
  Wulf + "Quality Assurance", Shane Kracht + "Allocations Tool". In each, the
  person's `Username` equals the email and the service account's does not.
  The other two are role mailboxes (`integrations@`, `product@`) held only by
  service accounts, where no `Username` equals the email.

So "exactly one match" alone would leave Eric Watkins unmatched; the
`Username` tie-break picks the person and still rejects the role mailboxes.

## Not covered

- Fixing the cause on Abstrakt's side (giving these people Gong seats, or
  linking their Gong profiles to Salesforce). Worth telling Anna; this change
  does not depend on it.
- Recording whether the id came from Gong or from the email match. It would
  need a new column; `am_via` describes the name match, not the link.

## Build notes

- Both repos have unmerged feature branches checked out
  (`hub-no-call-appointments` on 2026-12-30). Build this in a git worktree
  from `upstream/master`.
- Tests: a participant with no Gong link and a unique email gets the id; an
  email shared with a service account resolves to the user whose username is
  that email; a role mailbox resolves to nobody; an inactive or non-standard
  user does not match; Gong's link wins; the relink pass fills old rows and leaves matched ones alone.

## Open

1. How to run the one-off pass: job flag or migration (Tomas).
2. Whether to restrict the match to active users. A meeting run by someone
   who has since left would stay unmatched.
