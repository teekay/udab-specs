---
kind: spec
status: in-progress
area: appointment-emails
updated: 2026-12-30
repos: [udab-server]
summary: "MRM scorer: when Gong links no Salesforce user to the meeting's runner, match the runner by email. Built, uncommitted."
---

# MRM tab — match the runner to Salesforce by email

Raised by Anna's question on 2026-12-30: "what does runner not matched
indicate". Approved by Tomas 2026-12-30. A new PR, udab-server only.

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

- Match on the email, case-insensitive, among **standard** users
  (`UserType = 'Standard'`), active or not (Tomas 2026-12-30: people leave
  between a meeting and its scoring or relinking).
- One match: use it. Several: the one whose `Username` equals the email, if
  there is exactly one; failing that, the only active one; otherwise leave
  the participant unlinked, as today. See "Why emails are not unique" below.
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

Run as a flag on the existing job: `gong-mrm-score --relink-runners`, once
after deploy (Tomas 2026-12-30). No migration; it can be run again later if
more gaps appear.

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

## Matching inactive users too: impact

PROD read replica, 2026-12-30.

- The pool grows from 428 active standard users to 3,042 standard users.
- Nothing becomes ambiguous. Of the emails held only by inactive standard
  users, 2,545 have one user and 25 have several, and in all 25 exactly one
  user's `Username` equals the email.
- Inactive users keep their own address: on 2,509 of 2,614 the `Username`
  equals the email, so a departed person's email rarely points at someone
  else.
- Among the 136 internal participants (by email) on calls the scorer has
  read, 125 match an active staff user, 6 match only inactive ones (the name
  agrees on all 6), and 5 match nobody. So 6 people would be lost under an
  active-only rule.
- An inactive runner still shows by name in the report; the people lookup
  does not filter on active.

## Not covered

- Fixing the cause on Abstrakt's side (giving these people Gong seats, or
  linking their Gong profiles to Salesforce). Worth telling Anna; this change
  does not depend on it.
- Recording whether the id came from Gong or from the email match. It would
  need a new column; `am_via` describes the name match, not the link.

## As built (2026-12-30)

Worktree `udab-server-wt-mrm-runner`, branch `mrm_runner_email_match` from
`upstream/master`; working tree only, not committed.

- `users_by_email` and `_with_email_matches` in
  `app/services/gong_mrm_score.py`; `prepare()` fills the gaps Gong left.
- `relink_runners` in the same file, behind `gong-mrm-score
  --relink-runners` (honours `--dry-run`). It reuses Gong's link first, then
  the email, for the participant whose name is the row's `am_name`.
- Simulated on PROD (read replica, 2026-12-30): all 40 rows with no runner id
  resolve to exactly one staff user (19 scored MRMs, 21 set aside).
- A worktree cannot use `scripts/test.sh` (the container mounts the main
  checkout). Run the image against the worktree instead: `docker run --rm
  --network udab-server_default -v $WT/app:/app -v $WT/tests:/tests -v
  $WT/migrations:/migrations -v $WT/alembic.ini:/alembic.ini -e
  DB_CONNECTION_STRING=mysql+pymysql://root:root@mysql/udab_test_wt_runner
  ... udab-server-fastapi sh -c 'alembic upgrade head && python -m pytest
  ...'`, with its own `udab_test_*` database.

After deploy: run `gong-mrm-score --relink-runners` once.

## Build notes

- Both repos have unmerged feature branches checked out
  (`hub-no-call-appointments` on 2026-12-30). Build this in a git worktree
  from `upstream/master`.
- Tests: a participant with no Gong link and a unique email gets the id; an
  email shared with a service account resolves to the user whose username is
  that email; a role mailbox resolves to nobody; an inactive user matches; a non-standard
  user does not; an active user beats an inactive one sharing the email; Gong's link wins; the relink pass fills old rows and leaves matched ones alone.

## Open

Nothing.
