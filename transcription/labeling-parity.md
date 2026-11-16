---
kind: spec
status: draft
area: transcription
updated: 2026-10-26
repos: [udab-server]
summary: "Parity with the client's transcriber: four automated phrases added, keyterm=Abstrakt on call requests (+30 % spend)."
---

# Transcript labelling parity

Status: DRAFT, not approved. Raised by the client on 2026-10-23
(`Transcript_Labeling_Parity.md`, their doc, written against their own
transcriber at commit 5b1e693). They are retiring that transcriber and
reading AIQ transcripts instead; they want AIQ output to match it. Builds
on `v2.md` (which already mirrors their pipeline) and resolves part of
the "per-end-client keyterm" thread in `NOTES.md`.

## What the client measured

80 calls from 2026-10-21/22 (40 CloudCall, 40 Orum), transcribed by both
systems, aligned line by line. Speaker labels agree on 99.3 % of 9,680
lines; channel mapping and number formatting match. Every remaining
label difference is one of three automated wordings that AIQ leaves as
`Prospect`. Separately, nova-3 writes "Abstract" for the company name
unless biased.

Their diagnosis checks out against our code:

- Both rules in their §A are already ours. `_automated_speaker_keys` is
  their A1 (opening-IVR timing rule), `_matches_automated_phrase` is
  their A2 (phrase list); `diarize=true` + `multichannel=true` are
  already sent. The only difference is list contents.
- None of the three wordings is in `app/constants/automated_phrases.py`,
  and the timing rule cannot catch them: the screening greeting is
  followed by "Thanks, <name>. Please stay on the line" *after* the rep
  has started talking, so that voice's last word ends after the first
  human start.
- `keyterm` is not sent (`DEEPGRAM_PARAMS`, deliberately, see `v2.md`
  Keyterms).

One claim in their doc is wrong: adopting their list wholesale does
**not** "cover everything AIQ already catches". Ours has entries theirs
lacks (`press one`…`press nine` spelled out, `dial by name`,
`your call has been transferred`, `is not available to take your call`,
`record your message`, `para español, oprima`). Their list also has
entries we excluded on purpose because humans say them (`please stay on
the line`, `to better assist you`, `at the tone`); their own sample shows
these never mattered (the three wordings explain every diff), so adding
them buys nothing and risks relabelling a receptionist. Hence: add, do
not replace.

## Decision

### 1. Phrase list: add the four strings that explain the diffs

Append to `AUTOMATED_PHRASES` (lowercase, substring match as today):

```
record your name and reason for calling
see if this person is available
you may dial it at any time
press pound
press the pound key
```

Provenance: the client's `automated_phrases.txt`, restricted to the
entries their 80-call sample needed. `see if this person is available`
drops the leading "I'll" so the match does not depend on how Deepgram
renders the apostrophe. The `Caller`-channel guard stays: the rep's own
microphone is never `Automated`, whatever it says.

Not adopted (and why): `please stay on the line`, `to better assist
you`, `at the tone` (gatekeepers say them); `please continue to hold`,
`your call is now being forwarded` (already covered by `please hold` /
no observed miss); everything else in their list that we lack is
untested on real diffs and stays out until a reviewer reports a miss.

### 2. `keyterm=Abstrakt` on every call-transcription request

`DEEPGRAM_PARAMS` becomes a list of tuples so the param can repeat, with
one `("keyterm", "Abstrakt")` entry. Fixed code constant, site-wide: it
is Abstrakt's own name, said on every call, not end-client vocabulary.
The per-end-client source question in `NOTES.md` stays open and gets no
plumbing here (no setting, no SF field, no list beyond the one term).

Not adopted: the rest of the client's `keyterms.txt` (`OnCall
Compliance`, `RS Microwave`, CMMC jargon). Their doc says only Abstrakt
matters; the others are one end-client's vocabulary and would need the
per-end-client source first.

Dictation (`DICTATION_PARAMS`, appointment-email notes) is a different
path and is left alone.

**Cost.** Keyterm prompting is a paid add-on: $0.0013 per billed minute
on top of nova-3's $0.0043 (deepgram.com/pricing, read 2026-10-26), i.e.
**about +30 % on the whole transcription spend**, applied to every call
whether or not the name is said. Against the standing ≈$700/mo
assumption that is ≈ +$210/mo; at the transcribe-everything ceiling
≈ +$680/mo. The client's own transcriber already paid this on the same
calls, so it is not new money for them, but it must be stated before the
switch is flipped. `RATE_USD_PER_BILLED_MINUTE` in
`app/services/deepgram_billing.py` moves from 0.004345 to 0.005645 the
day the param goes live, so the spend report keeps tracking the invoice.

Zero-cost alternative, offered only if the client balks at the uplift:
rewrite whole-word `Abstract` → `Abstrakt` in post-processing. Rejected
as the default because it is blind (any genuine "abstract" gets
rewritten) and the client asked for the biasing explicitly.

### 3. No backfill

Forward-only, same as every previous labelling change (`v2.md`,
Resolved). Existing transcripts keep their labels and "Abstract". The
keyterm fix cannot be backfilled without re-transcribing (spend); the
label fix could be re-applied to the stored utterance JSON without
Deepgram, but nobody has asked, and a one-off relabel job over every S3
object is more work than the change itself. Escape hatch for a single
call stays what it was: delete the completed task row, re-request.

## Changes (built 2026-10-26, committed locally on `keyword-biasing-and-automated`, not pushed)

| File | Change |
|---|---|
| `app/constants/automated_phrases.py` | Five entries above, provenance comment |
| `app/services/deepgram_transcribe.py` | `CALL_KEYTERMS = ["Abstrakt"]`; `DEEPGRAM_PARAMS` is a list of pairs with one `keyterm` per term (an empty list is the off switch) |
| `app/services/deepgram_billing.py` | Base rate unchanged. `KEYTERM_ADDON_USD_PER_BILLED_MINUTE = 0.0013` applied only to tasks with `created_at >= KEYTERM_SINCE`; `estimated_cost_usd` takes the keyterm subset; `requested_with_keyterm()` for per-row use. **`KEYTERM_SINCE` is a placeholder (2026-10-27 00:00): set it to the PROD deploy timestamp in the merge PR.** |
| `app/services/transcription_jobs.py` | Cost query sums the keyterm subset (two more `CASE` columns); `JobCost` carries it; task export selects the task's `created_at` |
| `app/routes/transcription_job.py` | Tasks CSV prices post-go-live rows with the add-on |
| `tests/test_deepgram_transcribe.py` | **New** — request shape via `httpx.MockTransport`: six base params, `keyterm` repeated per term and case-preserved, `CALL_KEYTERMS` pinned to exactly `["Abstrakt"]`, dictation sends no keyterm, error surfacing |
| `tests/test_transcript_postprocess.py` | Parity cases quoting the client's sample lines (timing rule disabled by overlap so only the phrase list can fire), apostrophe variants, the accepted "please stay on the line" miss, human paraphrases stay `Prospect`, rep channel stays `Caller`, list hygiene |
| `tests/test_deepgram_billing.py`, `test_transcription_spend.py`, `test_transcription_job_routes.py` | Add-on formula, ~30 % uplift, subset-only aggregate, gate semantics, SQL shape, CSV pricing of a post-gate row |
| `scripts/local/deepgram_parity_probe.py` | **New** — off-pipeline e2e probe (below) |
| `NOTES.md` | Params, phrase list, cost, keyterm thread |

No migration, no setting, no UI. Why the date gate instead of a bigger rate
constant: cost is computed on read over all history, so a single bumped rate
would have re-priced every pre-go-live call by +30 % in the Transcriptions
tab and the CSV exports.

## Verification

### Off-pipeline e2e (before merge, your own Deepgram key)

Nothing in this step touches PROD, the DB, S3 or the job tables. The probe
runs the worker's two pure stages by hand: the exact Deepgram request the
worker will send, then the real post-processing.

1. Pull the recording URLs for the client's sample Tasks from the PROD
   replica (`.claude/skills/prod-readonly-db.md`):

   ```sql
   SELECT sf_id, Call_Recording_URL_Public__c, CallDurationInSeconds
   FROM sf_task
   WHERE sf_id IN ('00TRj000010n00DMAQ','00TRj000010mo5eMAA','00TRj000010nGa2MAE',
                   '00TRj000010nmHmMAI','00TRj000010n7o0MAA','00TRj000010nWxgMAE');
   ```

   Put them in a file as `<sf_id>=<url>` per line. CloudCall URLs carry
   their token and expire ~30 days after the call (these are from
   2026-10-21/22, fine); Orum URLs are anonymous and get `?raw=true`
   appended by the probe, as the worker does. Add two or three ordinary
   recent calls (any disposition) as controls for false positives.

2. Run, from `udab-server` with the venv active:

   ```
   DEEPGRAM_API_KEY=<your key> python scripts/local/deepgram_parity_probe.py \
       --out-dir /tmp/parity --urls-file /tmp/parity-urls.txt --baseline
   ```

   `--baseline` sends every recording twice (with and without the keyterm);
   drop it to halve the spend. Six calls × ~3 min × 2 ≈ 36 billed minutes
   per pass ≈ $0.20.

3. Read the printout against the client's doc:

   - the three sample lines come out `Automated` (listed under "Automated
     lines", and under "lines relabelled by the new phrase entries" — that
     diff is computed by re-running post-processing with the new entries
     removed, so it isolates this change from everything else);
   - `00TRj000010nWxgMAE` shows `OK` on the "Mackenzie with Abstrakt" line,
     and `MISS` on the same line in the `.nokeyterm` pass;
   - the control calls show no new `Automated` lines, and no human turn
     relabelled;
   - the `.txt` files are what the worker would store — eyeball one whole
     transcript for anything odd (ordering, labels, number formatting).

4. Optional: feed one `request_id` from the printout to
   `scripts/local/check_deepgram_cost.py` (edit `REQUEST_ID`) with the same
   key. `response.details.usd` ÷ billed minutes should land at
   ≈ $0.0056 (base + add-on), which confirms the add-on bills per channel.
   If it comes out at ≈ $0.0050 the add-on is per audio minute: halve
   `KEYTERM_ADDON_USD_PER_BILLED_MINUTE`.

### Off-pipeline e2e — RESULT (run 2026-10-26, personal key, nine recordings × two passes)

Input: the six client sample Tasks plus three recent Hub calls as controls
(one Orum, two CloudCall; `Appointment Set` / `KDM Pitched`, 2–4 min).
All six sample URLs were live on the replica (CloudCall expiries
2026-11-20). Raw responses and rendered transcripts kept locally under
the session scratchpad (`parity/<sf_id>[.nokeyterm].{json,txt}`).

| Task | Client's line | Result |
|---|---|---|
| `00TRj000010n00DMAQ` | screening greeting | `Automated` (was `Prospect`) |
| `00TRj000010mo5eMAA` | screening greeting, chopped into two utterances at 00:03 | both halves `Automated` — the split is why both clauses are on the list |
| `00TRj000010nGa2MAE` | "you may dial it at any time," | `Automated` (was `Prospect`); the other 7 menu lines already were |
| `00TRj000010nmHmMAI` | "you may dial it at any time." | `Automated` (was `Prospect`) |
| `00TRj000010n7o0MAA` | "…press pound for a company directory" | `Automated` (was `Prospect`) |
| `00TRj000010nWxgMAE` | "Mackenzie with Abstrakt" | `Abstrakt` ×2 with keyterm; `Abstract` ×2 without |
| `00TRj000010n00DMAQ` | (brand, not in client doc) | `Abstrakt` ×3 with keyterm; `Abstract` ×3 without |
| 3 controls | — | zero lines relabelled by the new entries; brand not said |

So: every label difference the client reported is closed by exactly the
new phrase entries (the probe isolates them by re-running post-processing
with the entries removed), the keyterm fixed 5/5 brand mentions and
changed nothing else, and the controls show no new relabelling of a human
turn. Durations/channels came back as expected (2 channels, Orum swap).

Side observation, pre-existing and out of scope: on the Orum control a
receptionist's "Apex. Please hold while I try to connect you." is
`Automated` through the long-standing `please hold` entry. A human saying
"please hold" is the known cost of that entry; nobody has complained.

Billing check: skipped. The personal key lacks `usage:read` (403 on
per-request lookups), and the client accepted the add-on pricing and
monitors spend herself. The request-id pair
`01a17b28-5eb0-7a61-969b-7502dd57077e` (keyterm) /
`01a17b28-6ed8-7032-8b18-7c6d38046056` (same audio, no keyterm) is kept
here in case anyone ever wants to measure the add-on with a scoped key.

### After deploy

- Set `KEYTERM_SINCE` to the deploy timestamp in the merge PR.
- The Transcriptions tab's estimated cost for the next day's jobs should
  read ≈ 30 % above the previous day's at equal minutes; older jobs must be
  unchanged.
- Re-run the five labelled sample Tasks through `POST
  /api/transcription-jobs` (delete their completed task rows first) and diff
  against the client's lines. Cents.
- Compare the first full day against the Deepgram console's usage; correct
  the add-on constant if the invoice disagrees with list price.

## Open questions

- [x] **Client sign-off on the keyterm add-on**: Anna accepted the
      add-on pricing on 2026-10-26 and will monitor Deepgram spend herself.
      Both items ship together.
- [ ] Does the keyterm surcharge bill per channel like the base rate?
      Assumed yes in the estimate. Not verified (personal key lacks
      `usage:read`); the client monitors the real spend, so this only
      matters for the Transcriptions tab's estimate. Correct the constant
      if her numbers disagree.
- [ ] `KEYTERM_SINCE`: keep the date gate (set to the deploy timestamp in
      the merge PR) or drop it for a plain rate bump — Tomas's call.
