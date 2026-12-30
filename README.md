# uDab specs

Specs, how-tos, research notes and handoff reports for the uDab platform, one folder per area. Every file carries frontmatter: `kind` (spec | howto | notes | handoff), `status` (draft = analysis, not approved; ready = approved, not built; in-progress = partially built; done = built and merged; superseded = a later doc changed the approach, see `superseded_by`; dropped = never built, abandoned), `area`, `updated` (date of the last status change), `repos`, `summary`.
This file is generated — do not edit by hand; run `python3 scripts/index.py` from `udab-specs/` after changing any frontmatter.
Reading rule: open the area's `NOTES.md` first, then only active specs (draft/ready/in-progress) for your area; don't open done/superseded docs unless doing archaeology. Areas without a `NOTES.md` gain one when their first living reference is needed.

## Transcription

- **Living reference:** [transcription/NOTES.md](transcription/NOTES.md) — read this first.

**Active**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [labeling-parity.md](transcription/labeling-parity.md) | spec | draft | 2026-10-26 | Parity with the client's transcriber: four automated phrases added, keyterm=Abstrakt on call requests (+30 % spend). |
| [late-url-sweep.md](transcription/late-url-sweep.md) | spec | in-progress | 2026-10-21 | URLs arriving after the 24 h poller window: LastModifiedDate tick + 45 d floor, retry cap, honest Hub states. |
| [cloudcall-url-heal.md](transcription/cloudcall-url-heal.md) | spec | draft | 2026-09-18 | Expired CloudCall URLs: one-off re-mint recovery (Software Advice) and the stamp-cloudcall-urls refresh/expiry patch. |
| [search-endpoint.md](transcription/search-endpoint.md) | spec | ready | 2026-09-09 | Transcript search for the call-quality team: filterable, cursor-paged GET /api/transcripts over produced transcripts. |

**Done**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [spend-report.md](transcription/spend-report.md) | spec | done | 2026-08-28 | Estimated Deepgram cost per run from sf_task durations, summary matrix, runs/tasks CSV exports (Transcriptions tab). |
| [auto.md](transcription/auto.md) | spec | done | 2026-08-24 | auto-transcribe poller: per-minute scan of new Pipeline Client/Active Tasks, single-flight worker, claimed-exclusion. |
| [v2.md](transcription/v2.md) | spec | done | 2026-08-03 | Milestone 1: diarized Caller/Prospect/Automated transcripts, disposition variant list, Orum recordings via ?raw=true. |
| [cloudcall-url-stamper.md](transcription/cloudcall-url-stamper.md) | spec | done | 2026-08-03 | stamp-cloudcall-urls: per-minute job resolving CloudCall recording URLs (SessionID + Leg==1) and PATCHing SF Tasks. |
| [cloudcall-api-notes.md](transcription/cloudcall-api-notes.md) | notes | done | 2026-07-30 | Reverse-engineered CloudCall ng-api auth and calls listing, with verified corrections (no leg=c, SessionID is the key). |
| [read-view.md](transcription/read-view.md) | spec | done | 2026-07-08 | Read-only Transcriptions tab on the Calls page: job list, task drill-down, shared TranscriptViewer, JWT list endpoints. |
| [deepgram-key-provisioning.md](transcription/deepgram-key-provisioning.md) | spec | done | 2026-06-14 | Server-minted short-lived Deepgram tokens for the native app, per-user stt_access/stt_model on sp_extension_version. |

<details>
<summary>Superseded / dropped</summary>

- [cloudcall-transcription.md](transcription/cloudcall-transcription.md) (spec, superseded, 2026-07-27) — superseded by [transcription/v2.md](transcription/v2.md): Original bulk transcription API: job tables, POST/GET /api/transcription-jobs, Deepgram by URL, S3 .txt, Batch worker.

</details>

## Appointment emails

- **Living reference:** [appointment-emails/NOTES.md](appointment-emails/NOTES.md) — read this first.

**Active**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [hub-mrm-runner-email-match.md](appointment-emails/hub-mrm-runner-email-match.md) | spec | in-progress | 2026-12-30 | MRM scorer: when Gong links no Salesforce user to the meeting's runner, match the runner by email. Built, uncommitted. |
| [hub-no-call-appointments.md](appointment-emails/hub-no-call-appointments.md) | spec | in-progress | 2026-12-29 | Hub MVP: appointments booked without a call as Appointments rows, from briefing drafts. PRs open (#990, #465). |
| [hub-mrm-saved-view.md](appointment-emails/hub-mrm-saved-view.md) | spec | draft | 2026-12-23 | Hub MRM tab: remember each user's filters and view, as the call tabs do. Draft; ask Anna first. |
| [hub-mrm-reporting.md](appointment-emails/hub-mrm-reporting.md) | spec | in-progress | 2026-12-23 | Hub MRM tab: reporting roll-up. Follow-up built: no restriction, tab opens on the viewer's account role. |
| [mrm-grader-fix.md](appointment-emails/mrm-grader-fix.md) | spec | in-progress | 2026-12-22 | MRM tab: the client's fairer grading prompt (p2), a quote per item. PRs open (server #975, client #457); then regrade. |
| [insights-export.md](appointment-emails/insights-export.md) | spec | in-progress | 2026-11-10 | Hub: CSV per transcribed call with the table's visible columns (call facts + AI insights), selected rows or a job. |
| [salesmanship-multiple-scorers.md](appointment-emails/salesmanship-multiple-scorers.md) | spec | in-progress | 2026-10-26 | Several AIQ users score one call: one Salesmanship card per scorer, all cards in the flyout and the column, no average. |
| [pitch-dq-flag.md](appointment-emails/pitch-dq-flag.md) | spec | in-progress | 2026-10-26 | Pitches: Potential DQ column from the insights extraction checked against the CID qualifiers; filter, sort, no backfill. |
| [salesmanship-scorecard.md](appointment-emails/salesmanship-scorecard.md) | spec | in-progress | 2026-10-21 | AM fills a Salesmanship card per call in the Hub flyout; written to SF (new record type), mirrored at once, filterable. |
| [hub-records-summary.md](appointment-emails/hub-records-summary.md) | spec | draft | 2026-10-13 | Procedural sentence above the Hub table (count, excellent, DM, needs review, avg stars) from one aggregate query. |
| [hub-vs-transcriber-delta.md](appointment-emails/hub-vs-transcriber-delta.md) | spec | draft | 2026-10-08 | What the auto-transcriber transcribes that the Hub never shows: three classes measured on PROD, client questions. |
| [call-queue-sales-enablement.md](appointment-emails/call-queue-sales-enablement.md) | spec | draft | 2026-09-23 | Sales Enablement calls in the call queue: third tab over a rep-department population, no client account, own columns. |
| [consoles-mockup-analysis.md](appointment-emails/consoles-mockup-analysis.md) | notes | draft | 2026-09-14 | Delta analysis of the client's appointment/pitch console mockups vs. what the platform, SF and AI pipeline have today. |

**Done**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [hub-mrm-tab.md](appointment-emails/hub-mrm-tab.md) | spec | done | 2026-12-21 | Hub MRM tab: Gong MRMs scored with Engage's 10-point prompt, rolled up per Pipeline account. Merged; deploy steps open. |
| [engage-mrm-scorecard-handoff.md](appointment-emails/engage-mrm-scorecard-handoff.md) | handoff | done | 2026-12-21 | Engage's own developer guide to its MRM scorecard (2026-12-15): the system the Hub MRM tab was ported from. |
| [call-queue-download-all.md](appointment-emails/call-queue-download-all.md) | spec | done | 2026-11-22 | Download all: Batch job zips every transcribed call matching the queue filters to S3; pre-signed URL, no table. |
| [hub-sorting.md](appointment-emails/hub-sorting.md) | spec | done | 2026-10-07 | Every Hub column but Callback sorts; built on hub-sorting (both repos), scorecard index migration, PROD timings and A/B. |
| [hub-performance.md](appointment-emails/hub-performance.md) | spec | done | 2026-10-06 | Hub load time: every page-load query timed on PROD, rewrites timed on the replica, covering index A/B done locally. |
| [hub-empty-cells.md](appointment-emails/hub-empty-cells.md) | spec | done | 2026-10-06 | Replace every Hub dash with a reason: five kinds of empty counted on PROD, one word per cause, one sweeper fix. |
| [call-queue-round-2.md](appointment-emails/call-queue-round-2.md) | spec | done | 2026-10-06 | Call queue round 2: pitch calls join the population and Kind filter; per-call and bulk (ZIP) transcript export. |
| [call-insights.md](appointment-emails/call-insights.md) | spec | done | 2026-10-06 | Per-call structured insights from transcripts: PoC done, V1 built locally on the adherence pattern; awaiting review. |
| [call-queue.md](appointment-emails/call-queue.md) | spec | done | 2026-09-11 | AM list of transcribed appointment calls: saved audio, team sync, API and client page. Shipped to prod; round 2 follows. |

## ZoomInfo exit

- **Living reference:** [zoominfo-exit/NOTES.md](zoominfo-exit/NOTES.md) — read this first.

**Active**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [archive-defense.md](zoominfo-exit/archive-defense.md) | spec | in-progress | 2026-09-04 | Archived 5x5 persons count as a defense: matcher archive pass, 2 reason codes, indexes. Built 2026-09-04, unmerged. |
| [archive.md](zoominfo-exit/archive.md) | spec | in-progress | 2026-08-21 | Umbrella: archive ZoomInfo-only prospects and delete SF contacts; decisions, keep rules, slices, open client questions. |

**Done**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [dump-delete-list.md](zoominfo-exit/dump-delete-list.md) | spec | done | 2026-08-24 | --dry-run --dump-delete-list: per-shard delete-candidate CSV for an admin Data Loader delete, plus a merge script. |
| [delete-test-batch.md](zoominfo-exit/delete-test-batch.md) | spec | done | 2026-08-21 | --delete-contacts --max-deletes N: capped live SF contact deletion, provenance columns on sf_contact, deletions CSV. |
| [slice0-dev.md](zoominfo-exit/slice0-dev.md) | spec | done | 2026-07-21 | Slice 0 dev spec: 5x5 email matcher, decision engine + reason codes, dry-run CLI and reports, legacy pipeline teardown. |

## Extension

**Done**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [token-reset-and-embed-auth.md](extension/token-reset-and-embed-auth.md) | handoff | done | 2026-08-17 | Admin sp_user_token reset button, and why blank/deleted token rows cause silent Error 1013 in embeds with no 403/logout. |
| [403-auth-fix.md](extension/403-auth-fix.md) | spec | done | 2026-07-03 | apiFetch wrapper and global $.ajaxError handler so any 403 clears the extension session and forces re-login. |

## Talk track

- **Living reference:** [talk-track/NOTES.md](talk-track/NOTES.md) — read this first.

**Active**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [edges-and-portals.md](talk-track/edges-and-portals.md) | notes | draft | 2026-09-07 | Design note: Talk Track edges that link to entrypoints, and rethinking entrypoints/portals in the flow graph. |
| [account-filters.md](talk-track/account-filters.md) | spec | in-progress | 2026-08-21 | Iteration 1 shipped (exact account autocomplete on the Talk Track list); record type/status filters and roll-up open. |
| [practice-mode.md](talk-track/practice-mode.md) | spec | draft | 2026-07-17 | Proposal: AI roleplay practice mode in the talk track iframe via server-mediated Claude SSE and ElevenLabs STT/TTS. |

**Done**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [session-id-postmessage.md](talk-track/session-id-postmessage.md) | spec | done | 2026-10-16 | Embed iframe posts its session id to the Salesforce page; signed parent_origin names the embedding page. |
| [sf-task-session-link-report.md](talk-track/sf-task-session-link-report.md) | spec | done | 2026-08-02 | Per-record unmatched report (detail + summary CSV to S3) with diagnosed reasons for the session-link job, both sides. |
| [sf-task-session-link.md](talk-track/sf-task-session-link.md) | spec | done | 2026-07-12 | Daily job stamping Talk_Track_Session_Id__c on SF call Tasks by dialed number + contact + 1h window. |

## DNC

**Done**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [client-domain-dnc.md](dnc/client-domain-dnc.md) | spec | done | 2026-07-02 | Add each Active/On Hold account's website domain to its DNC list (reason 'Client Domain'): backfill command + sync hook. |

## Infra

- **Living reference:** [infra/NOTES.md](infra/NOTES.md) — read this first.

**Active**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [salesforce-auth-modernization.md](infra/salesforce-auth-modernization.md) | spec | in-progress | 2026-12-17 | Off the SF username-password grant before 2027-02-20: client credentials for jobs, Salesforce sign-in for people. |
| [server-code-cleanup.md](infra/server-code-cleanup.md) | spec | draft | 2026-12-01 | Ranked udab-server cleanup backlog (~5,000 removable lines): SF sync upsert, dead code, search criteria, vendor reports. |
| [read-replica-rollout.md](infra/read-replica-rollout.md) | spec | in-progress | 2026-10-19 | Move all read traffic off the Aurora writer: auth middleware first, Hub sibling reads, then ~160 clean read routes. |

**Done**

| doc | kind | status | updated | summary |
|---|---|---|---|---|
| [local-db-collation-align.md](infra/local-db-collation-align.md) | howto | done | 2026-10-13 | Recipe to make a local dev DB match PROD charsets/collations per column, with loss guard, backup and FK handling. |
| [ci-database-and-asyncio-fixes.md](infra/ci-database-and-asyncio-fixes.md) | spec | done | 2026-07-17 | CI gets a fresh schema-only MySQL sidecar; the Docker image copies pytest.ini so async tests no longer silently skip. |
