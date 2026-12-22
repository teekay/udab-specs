---
kind: spec
status: in-progress
area: appointment-emails
updated: 2026-12-22
repos: [udab-server, udab-client]
summary: "MRM tab: the client's fairer grading prompt (p2), a quote per item. PRs open (server #975, client #457); then regrade."
---

# MRM tab — grader fix (prompt p2)

Client doc: "MRM Grader Fix for Engage" (received 2026-12-22). It was written
for Engage, whose MRM scores came out lower than the original Retention
Predictor app on the same calls (6.05 against 7.7 on 20 October calls). The
Hub runs the same prompt word for word, so it has the same problem. Builds on
[hub-mrm-tab.md](hub-mrm-tab.md).

## Evidence (PROD read replica, 2026-12-22)

- 1,125 rows: 558 scored MRMs, 491 read and set aside as not an MRM, 76 never
  read. All completed rows are on prompt `p1`, model
  `us.anthropic.claude-sonnet-5`. Calls from 2026-11-02 to 2026-12-22.
- Average score **6.00**. Pass rate per item:

| Item | Pass | Rule changes |
|---|---|---|
| 1. Built rapport | 88% | no |
| 2. Set the agenda | 48% | yes |
| 3. Last month's action items | 49% | yes |
| 4. Asked the PSS | 54% | no |
| 5. What's new | 45% | yes |
| 6. Our pipeline | 70% | yes |
| 7. Their pipeline | 84% | no |
| 8. Referral / upsell | 50% | no |
| 9. Recapped action items | 34% | yes |
| 10. Confirmed next meeting | 79% | no |

- Largest reply so far: 1,404 output tokens. 3 of the 558 scored MRMs had
  lines cut from the middle (19 on average).
- No `sp_role` holds `MRM` or `All MRMs`, so nobody has seen the `p1` scores.
- All 20 of the client's test calls are in `gong_call` with a transcript;
  none has a score row (they predate `SCOPE_START`).

## What changed in the rules

| Item | p1 | p2 |
|---|---|---|
| 2. Set the agenda | Explicit agenda or hard-stop check | An informal preview counts. Just jumping into the portal does not. |
| 3. Last month's action items | Both sides' items, intended vs actual impact | Following up on one specific open item from last time counts |
| 5. What's new | "What's new since we last met?" or marketing talking points | Any real question about their business, or any Abstrakt update |
| 6. Our pipeline | Production metrics, a passing dial count is not enough | Two specifics are enough. A single passing dial count still is not. |
| 9. Recapped action items | SMART recap with named owners on both sides | Two specific next steps with a clear owner, anywhere in the call |

"Be honest and strict" is gone. The reply gains `evidence`: a short quote and
timestamp per item, or "none".

## Decisions

| Decision | Source |
|---|---|
| The client's prompt replaces ours word for word; `PROMPT_VERSION` is `p2`. | Client doc, step 1 |
| Model stays Sonnet on Bedrock. | Client doc: tested on Sonnet |
| `evidence` is read from the stored `reply`; no new column, no migration. | Tomas's default |
| The card stays the score. Code does not overrule a true item whose quote is "none". | Client doc, step 6: the math is unchanged |
| Transcript lines now start with `[mm:ss]`, so the model has a time to cite. | The prompt asks for a timestamp; our lines had none |
| The flyout shows the quote when a check or X is clicked. | Client doc, step 4 ("if you can") |
| Regrade everything since 2026-11-01. Nothing earlier exists here, so "since July" does not apply. | Client doc, step 7 |

## As built (branch `mrm_grader_fix`; PRs udab-server #975, udab-client #457)

udab-server:

- `app/prompts/gong_mrm_score.py`: new prompt, `p2`, `evidence` in the tool
  schema ahead of `card` and in `MrmReply`.
- `app/services/gong_mrm_score.py`: `MAX_OUTPUT_TOKENS` 2400 → 3000;
  `[mm:ss]` on transcript lines; `item_evidence()` reads the quotes from a
  stored reply and drops "none".
- `app/constants/mrm.py`: the five changed item descriptions.
- `GET /account-mrms/meetings/{id}`: each item carries `evidence` (null when
  there is none, and on every `p1` row). Lists do not send it.

udab-client: `AccountMrmFlyout.vue`. An item with a quote has a clickable
mark that opens the quote under it.

Not changed: the transcript budget (20,000 characters from the start, 50,000
from the end). It bit on 3 of 558 scored MRMs.

## Rollout

1. Deploy both repos. From then on the scheduled run scores new meetings on
   `p2`; old rows stay on `p1` until step 3.
2. Score the test calls and compare with the table below:

   ```
   gong-mrm-score --call-id 4520559504768014465 --call-id 3064108823965841280 ...
   ```

   Pass: average around 7.2 to 8.2, item 9 on roughly 16 or more of the
   calls, Cirrus Construction at about 5 or below, and not every call at 8+.
   The rows stay in the tab as October meetings.
3. Regrade: `gong-mrm-score --regrade --since 2026-11-01 --limit 300`, repeated
   until it selects nothing. It redoes all 1,049 completed rows, the 491
   set-aside ones included; about $50 to $60 at $0.05 a meeting.
4. Assign `MRM` / `All MRMs` only after the regrade, so nobody sees the jump.

A row being regraded is `pending` and off the tab for the seconds it takes. A
regrade that fails leaves the row `failed` and hidden until a later run
retries it (5 attempts).

## The client's 20 test calls

Marks are items 1 to 10 from the original app (1 = done).

| Date | Account | Gong call id | Original marks | Score | Engage before |
|---|---|---|---|---|---|
| Oct 19 | Elmer's (Cascade Services LLC) | 4520559504768014465 | 1111111111 | 10 | 8 |
| Oct 19 | CSI Renovations and Roofing of Florida | 3064108823965841280 | 1011101011 | 7 | 7 |
| Oct 16 | Intelligent Energy Light and Power LLC | 6989375254169909990 | 1100111011 | 7 | 5 |
| Oct 16 | Eco Energy Services | 1988221226377202595 | 1001111011 | 7 | 5 |
| Oct 16 | Mechanical Preservation Associates Inc. | 7813702871511350738 | 1101111111 | 9 | 6 |
| Oct 16 | Mission Mechanical Corporation | 8216895895990513990 | 1011111111 | 9 | 8 |
| Oct 15 | Farha Roofing - Denver | 8695693387425326147 | 1101011010 | 6 | 5 |
| Oct 14 | Hayden Paving | 1660325681401651570 | 1010111011 | 7 | 7 |
| Oct 14 | GURU | 797608401955996096 | 1101111010 | 7 | 6 |
| Oct 14 | Hamm's Construction | 8983691692776838372 | 1010111011 | 7 | 5 |
| Oct 14 | Innovative Roofing Solutions | 3849366352541250121 | 1111111011 | 9 | 8 |
| Oct 14 | DDP Roofing Services Inc. | 6912194647610168909 | 1011111101 | 8 | 6 |
| Oct 14 | Myrick Mechanical | 3401825422121476105 | 1110011010 | 6 | 3 |
| Oct 13 | Tolin Mechanical - Phoenix | 4597336055452180763 | 1101111111 | 9 | 8 |
| Oct 13 | Quality First Services Inc | 1743529588993438776 | 1111111111 | 10 | 7 |
| Oct 13 | Integratech Inc. | 85639665430511970 | 1110111011 | 8 | 3 |
| Oct 13 | Horcher Construction Inc | 357377210631234670 | 1000111011 | 6 | 4 |
| Oct 13 | Cirrus Construction Inc. | 1415887835029425031 | 1010101000 | 4 | 3 |
| Oct 13 | Integrity Maintenance Solutions | 546280129642626088 | 1001111111 | 8 | 9 |
| Oct 19 | PCI Services (HVAC / Piping) | 2035360599729498476 | 1111111111 | 10 | 8 |

Matched by account name and US Central day; each account had one MRM-titled
call that day except Hamm's (the other was a website and SEO meeting).
**Integratech is now Canceled**, so the Hub settles it as
`no_active_pipeline_account` and never reads it: 19 of the 20 can be tested
here. Without it the original app's average over the 19 is 7.7.

## Not checked

- The prompt against a real model. Tests fake Bedrock; step 2 is the first
  real run of `p2`.
- The flyout's quote in a browser. Covered by a component test only.
