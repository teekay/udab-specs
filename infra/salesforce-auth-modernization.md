---
kind: spec
status: in-progress
area: infra
updated: 2026-12-17
repos: [udab-server, abstrakt-intelligence-extension, udab-client]
summary: "Off the SF username-password grant before 2027-02-20: client credentials for jobs, Salesforce sign-in for people."
---

# Salesforce auth modernization — off the username-password grant

Status: IN-PROGRESS (2026-12-17) — phases 1–5 and the Sequencer are in PROD. Left: surveys (phase 6),
the extension (7), cleanup (8). See "Review 2026-12-17" in section 5.

## 1. Why, and by when

Salesforce enforces the release update "Retirement of OAuth 2.0 Username-Password Flow for
Connected Apps" on **2027-02-20**. After that date every `grant_type=password` token request
fails, with no opt-out. Every Salesforce call `udab-server` makes starts with that grant, so on
that date all Salesforce jobs, the extension and the embeds stop working unless this ships.

Sources (the developer.salesforce.com pages refuse automated fetches; these were read through
search results, so re-read them by hand before committing to dates):

- https://help.salesforce.com/s/articleView?id=005461279&language=en_US
- https://help.salesforce.com/s/articleView?id=release-notes.rn_security_unpw_flow_retirement.htm&language=en_US&release=262&type=5

Not affected: the REST API version (v62.0, supported), and SOAP (unused; the dead
`simple-salesforce` dependency was removed on `soap-cleanup`).

To confirm the org is in scope: Setup → Release Updates in PROD and QAFull. If the entry is
missing, the flow is already blocked there.

## 2. How it works today

One class, `Sfdc` (`app/services/sfdc.py`), one grant, two kinds of principal.

### 2.1 Integration user (no person involved)

`Sfdc()` + `initialize()` loads `sfdc-prod-username` / `sfdc-prod-password` (or the sandbox pair)
from the `Setting` table and runs the password grant against a connected app whose consumer key
and secret are constants in `sfdc.py`. Tokens are cached in-process for 30 min per credential
hash. 53 construction sites: every sync, poller and CLI job, plus a few routes.

### 2.2 A person's own Salesforce credentials

Login takes the person's Salesforce email and password, verifies them with the password grant
(`authenticate_user`) and returns an "AIQ token": AES-encrypted
`[auth_until, email, password, sf_user_id]` (`helpers/sf_auth.py`). **The token is the password.**
It lives in two places:

| Store | Written by | Read by |
|---|---|---|
| `chrome.storage.local` | extension popup login | every extension call; `validate_token` decrypts it and runs the password grant as that person |
| `sp_user_token` (one row per SF user id) | extension login, survey embed login, talk-track login (all upsert) | survey embed, talk-track embed, sequencer jobs |

Login surfaces that collect a Salesforce password:

| Surface | Where | Endpoint |
|---|---|---|
| Extension popup | `popup.html` / `popup.js` (shell, not versioned code) | `POST /aiq-extension/authenticate` |
| Survey embed (iframe in Salesforce) | `templates/survey.html`, shown when no stored token | `POST /survey/authenticate` |
| Talk-track embed | `templates/talk_track.html` | `POST /talk-track/login` |

Callers that act as a person:

- **Interactive:** 18 extension routes and 7 talk-track routes behind `validate_token`; the
  survey routes take `aiqToken` as a query parameter (the page embeds it in its HTML).
- **Person absent:** the sequencer (`commands/sequencer/process.py`, `prospect_upload.py`) decrypts
  the stored row of the triggering user, else the strategy creator, else falls back to the
  integration user.

Lifetime: `EXTENSION_AUTH_TTL = 100000` s, but both the extension and the server compare against
`auth_until + TTL`, so a login lasts about 55 hours.

Known weaknesses this change removes: reversible Salesforce passwords for every user in
`sp_user_token` and in browser storage; the password travelling in URLs; MFA and SSO bypassed; a
password change silently breaking embeds (see
[../extension/token-reset-and-embed-auth.md](../extension/token-reset-and-embed-auth.md)).

## 3. Target design

### 3.1 Integration user → OAuth client credentials flow

- Token request: `grant_type=client_credentials` with consumer key and secret, sent to the
  **My Domain** token URL (`amg.my.salesforce.com`, `amg--qafull.sandbox.my.salesforce.com`);
  `login.salesforce.com` does not serve this flow.
- The Salesforce app names a "Run As" user. Set it to today's integration user so record
  ownership, permissions and audit fields do not change.
- No refresh token; on expiry request a new access token. The existing 30-min cache and
  retry-once-on-`INVALID_SESSION_ID` logic stay.
- Consumer key and secret move out of source into environment/secret config.
- The four `sfdc-*-username/password` settings become unused and are deleted after cutover.
- No user-visible change.

JWT bearer is the alternative (certificate instead of secret). Client credentials is recommended:
same security posture for a server-held secret, less setup.

### 3.2 People → web server (authorization code) flow, server-side

The person signs in on Salesforce's own page; the server receives an authorization code, swaps it
for an access token and a **refresh token**, and stores the refresh token. Nobody types a
Salesforce password into our UI and we never see one.

- `GET /sf-oauth/start` → redirect to `https://amg.my.salesforce.com/services/oauth2/authorize`
  (PKCE, signed `state` carrying the surface and return target).
- `GET /sf-oauth/callback` → exchange code, read the identity URL for the SF user id, upsert
  `sp_user_token` with the encrypted refresh token, hand the surface an AIQ token.
- **AIQ token** keeps its encrypted envelope and expiry but carries no secret:
  `[auth_until, username, null, sf_user_id]`. `validate_token` resolves the person from it and
  `Sfdc` loads that person's refresh token from `sp_user_token`.
- `Sfdc` gets two credential modes behind one interface: integration (3.1) and user (refresh
  token → access token, cached per SF user id). `set_credentials(username, password)` goes away.
- A refresh that fails with `invalid_grant` (revoked or expired) deletes the row and returns the
  existing 403 "Re-authentication required", which the extension already handles.
- Sequencer keeps its order: triggering user → strategy creator → integration user. It works for
  absent users as long as their refresh token is alive, so the app's refresh-token policy must be
  "valid until revoked" (or a long fixed window; see 7).
- Scopes: `api refresh_token`.

### 3.3 Salesforce-side setup (needs the org admin)

Two External Client Apps (Salesforce's replacement for connected apps; the password flow will
never be offered on them, which is fine):

| App | Flow | Notes |
|---|---|---|
| AIQ Integration | client credentials | Run As = integration user; secret held only by the server |
| AIQ Sign-in | web server + refresh token | callback URLs for prod and local; "Admin approved users are pre-authorized" so nobody sees a consent screen |

Reconfiguring the existing connected app instead (enable both flows, set Run As, add the callback
URL) also works and keeps the current consumer key; it is still admin work in Setup. Either way
no slice can be exercised against Salesforce, in QAFull or PROD, until the admin has done it.
Salesforce only needs the **server** callback URL (`…/sf-oauth/callback`); the
`chromiumapp.org` URL is where our server sends the extension afterwards and is not registered
in Salesforce.

Separate apps keep a leaked sign-in secret from yielding integration-user access. Both must also
exist in QAFull. One app with both flows enabled would work and is less admin effort; decide with
the admin.

### 3.4 QAFull as delivered (2026-12-11)

The Salesforce developer set QAFull up and documented it ("AIQ - Authorization + API
verification - QAFull"). What it fixes for the design:

- **One** External Client App, "AIQ Integration", serves both flows (settles decision 5). Its
  secret therefore yields System Administrator access through client credentials; treat it as an
  admin credential.
- Client credentials Run As user: Abstrakt Service User (`product@abstraktmg.com.qafull`), stated
  to be the user AIQ uses in production today.
- All endpoints on `https://amg--qafull.sandbox.my.salesforce.com` (authorize and token).
- Callback URLs registered exactly as proposed: `https://api.abstraktintelligence.com/sf-oauth/callback`
  and `https://local.abstraktintelligence.com:8800/sf-oauth/callback` (local: QAFull only). The
  path is now fixed.
- PKCE is required (`S256`).
- **Refresh-token rotation is on**: every refresh returns a new refresh token and the old one
  stops working. Several server processes and CLI jobs can act for the same person, so the
  refresh must be serialized per user (row lock on `sp_user_token`) and the current access token
  kept in that row for the others to reuse. A refresh that loses a race would otherwise log the
  person out.
- **A refresh token expires after 30 days without use.** This sets the upper bound for decision 1
  and for the sequencer: a person idle for 30 days is treated as absent and the job falls back to
  the integration user, as it does today when no stored credentials exist.
- Only users assigned the **"AIQ OAuth Access"** permission set can sign in; others get
  `OAUTH_APP_ACCESS_DENIED` ("user is not admin approved"). The callback must turn that into a
  readable message, and assigning the set becomes part of onboarding an extension user.
- Their examples use API v68.0; we stay on v62.0 (supported) — no change needed.
- Credentials arrive through a one-time Keeper link; nothing secret is in the document.

PROD (per Tomas, 2026-12-11): set up the same way, and the legacy login already is the product@
service user, so switching a job to client credentials does not change who it runs as.

Still open after this: the same setup in PROD (and who assigns the permission set to every
extension user there before cutover), and whether login IP ranges affect token requests from the
AIQ servers.

## 4. What changes for people

### 4.1 Extension popup

- Email and password fields are replaced by one **"Sign in with Salesforce"** button.
- It opens a Salesforce window. A person already signed in to Salesforce in that Chrome profile
  should pass straight through; otherwise they see the real Salesforce login, including SSO and
  MFA if the org uses them.
- Mechanism: `chrome.identity.launchWebAuthFlow` from the background service worker (a popup
  closes on focus loss and would drop the result). The server's callback redirects to
  `https://<extension-id>.chromiumapp.org/…` with a one-time code the worker swaps for the AIQ
  token. Needs the `identity` permission in `manifest.json`.
- `popup.html`, `popup.js`, `background.js` and `manifest.json` are shell files, so this ships as
  a new build of the extension that IT rolls out, not only as a new versioned script. It is an
  **in-place update**: the `key` in `manifest.json` stays untouched, so the extension id
  (`lamfcmbibbjfokcjahklpalhfcenjmlg`) and the data in `chrome.storage.local` carry over. No
  uninstall or reinstall.
- Everyone signs in once after cutover; old tokens stop working.

### 4.2 Survey and talk-track embeds inside Salesforce

- The inline email/password form is replaced by a **"Connect Salesforce"** button. Salesforce
  login pages refuse to render inside an iframe, so the button opens a small window and the
  embed continues when it closes.
- A person who has signed in through the extension already has a stored refresh token and sees no
  prompt, as today.
- Talk Tracks are on hold; the talk-track embed gets the same minimal treatment, no redesign.

### 4.3 Admins

- "Reset Salesforce token" on the extension Versions tab keeps working (it deletes the stored
  row; now that row is a refresh token).
- The Salesforce username/password settings disappear.

### 4.4 Behaviour that shifts without a UI change

- Sign-in can last much longer than 55 hours (decision in 7).
- A Salesforce password change no longer breaks a person's session or their embeds — to verify;
  it depends on org session settings.
- Deactivating a user in Salesforce or revoking the app for them cuts access on the next refresh.

## 5. Phases

Revised 2026-12-11: migrate gradually, one integration at a time, least important first; the
extension goes last. PROD has the same Salesforce setup as QAFull. Testing uses QAFull.

**Mechanism.** (Phase 1: `Sfdc(client_credentials=True)` opted one call site in; from phases 2–4
it is the default and `client_credentials=False` opts out.) The client id and secret live in `sp_setting` (rotated on the Settings page, no redeploy):
`sfdc-prod-client-id` / `sfdc-prod-client-secret` and the `sfdc-sandbox-*` pair. When either value
of the active environment's pair is empty, the call site **falls back to the password grant** and
logs a warning; there is no fallback on a failed token request. In production the token URL
switches to `amg.my.salesforce.com`. Tokens are cached separately from password-grant tokens.

Consequences: a phase can deploy before the PROD values are entered (it keeps using the password
grant until they are), and clearing the two settings rolls a migrated integration back without a
deploy. The fallback and the four `(legacy login)` settings go away in the cleanup phase.

**Settings page.** `sp_setting` gains `setting_group` and `sort_order`; `GET /settings` returns
the group and orders by `sort_order, id`; the page lists ungrouped settings first, then one
section per group (Salesforce, Email, CloudCall, Gong, WhatConverts, Dynadot, Microsoft Teams).
New settings join a group by setting both columns in their migration.

Known and unchanged: `GET /settings` returns every public setting's value, secrets included, to
any signed-in user. The client secret is a System Administrator credential, as the existing
service-user password in the same table already is. Masking `password` values for users without
Manage Settings would be a separate change.

| Phase | Scope | State |
|---|---|---|
| 1 | Settings (4 new rows, groups, page sections) + mechanism with fallback + `gtmetrix` (one read-only Account query). Migration `0631084bbee2`; server and client change together | **in PROD 2026-12-14**: `gtmetrix` got its token from `amg.my.salesforce.com` with the production client id and secret |
| 2–4 | Collapsed into one change (decided 2026-12-14, after phase 1 worked in PROD): client credentials becomes the **default** for every `Sfdc()` that acts as the service user — all jobs and the service-user routes. `set_credentials()` (a person's own login) and `authenticate_user` stay on the password grant and the `login.salesforce.com` URL. Empty client settings still fall back to the password grant. Token log line names the grant. Deleting the four `sfdc-*` login settings waits for phase 8 | **in PROD** (#945); verified on QAFull (service user via client credentials, a user via `set_credentials` via password) |
| 5 | Server sign-in (`/sf-oauth/start`, `/sf-oauth/callback`) + Talk Track as the pilot (decided 2026-12-15: on hold, so it can be tested in PROD without affecting anyone). Sign-ins live in a **new table** `sp_sf_oauth_token`, so `sp_user_token` and everything reading it stay untouched; no dual-format rows. `sf_oauth.act_as_user(sfdc, sf_user_id)` makes a client act as the person; refreshes hold a row lock because of rotation | **in PROD 2026-12-17** (#949, #952, #955, #958; client #447), migration `f984022807bc`. Real sign-in tested on QAFull 2026-12-16: stored encrypted, requests run as the person, renewal and rotation work (also four at once), a rejected token recovers. PR #949. PROD needs the permission set on every Talk Track previewer |
| 6 | Survey embed: same popup, plus reading `sp_sf_oauth_token` for its Salesforce writes. First real use of refresh. | merged 2026-12-17 (#962), no migration. Tested on QAFull with a stored password, a refused password followed by a real sign-in, and saves with the sign-in. Open: try it inside Salesforce in PROD |
| 7 | Extension "Sign in with Salesforce" | PRs open 2026-12-17: udab-server #964, extension #34 (3.5.5). No migration. Tested on QAFull: old login across the update, a real sign-in, loading and saving a contact with it |
| 8 | Cleanup before 2027-02-20: remove password endpoints, `authenticate_user`, `set_credentials`, the hardcoded consumer key/secret; purge old `sp_user_token` rows | — |

Notes from phase 5 (2026-12-15):

- Talk Track needs the login only to know who the person is; it never calls Salesforce as them. The
  login shows in `/talk-track/show/{id}`, not in `/talk-track/embed`, which trusts its signed link.
- The survey panel inside a talk track still asks for a password until phase 6.
- The callback address comes from the `aiq-api-base` setting only. Stage has no registered callback.
- Sign-ins have their own key (`services/sign_in_crypto.py`, setting `sf-sign-in-keys`, generated per
  environment by the migration), separate from `EXTENSION_ENCRYPT_KEY`, a literal in the source. It is not
  a regular setting (udab-server #958, udab-client #447): never listed, edited or shown, only replaced
  from the Settings page. Routine: stored sign-ins are re-encrypted at once, the old key retires after
  about two days (the longest life of an AIQ token plus a day; raise `OVERLAP` with it). Emergency: the old
  key stops, stored sign-ins are deleted, everyone signs in again. No table of its own for now (Tomas
  2026-12-17); reconsider if API keys get the same treatment.
- Every encrypted value is bound to a purpose (pending cookie, AIQ token, stored token). Before that the
  pending cookie, which anyone can get, passed as a login on the extension routes (review 2026-12-16,
  fixed before merge).
- `GET /settings` gave every signed-in user all values, secrets included. Branch `hide-secret-settings`
  empties them without Manage Settings (#955). #949, #952 and #955 were merged to master 2026-12-17.
- Sequencer, calls channel (built 2026-12-16, branch `sequencer-salesforce-sign-in`, stacked on #949;
  `integration/record_creator.py`): act as the person who started the run if they have a live sign-in,
  else as the strategy creator if they do (kept as before, Tomas 2026-12-16), else create as the service
  user with `CreatedById` set to the first of the two with a synced Salesforce user. Stored passwords are
  no longer read. `OwnerId` is always sent, as before. Choose once, before the first record. If the sign-in dies mid-run,
  switch to the service user. Never retry a record Salesforce rejected as the service user: it skips
  validation rules. Never retry a timeout: the record may exist.
  - Tested on QAFull 2026-12-16: the service user can set `CreatedById` on Contact and Company__c;
    LastModifiedBy stays the service user. A contact without a phone was refused for a person ("The Phone
    field cannot be blank") and accepted for the service user.
  - An inactive user is accepted as `CreatedById`; an id not in the org fails the record.
  - PROD has "Set Audit Fields upon Record Creation" on the service user (permission set "Audit Fields"),
    verified by query 2026-12-16; `CreatedById` is settable on create on both objects. "AIQ OAuth Access"
    in PROD: part of the permission set group "All Employees" since 2026-12-16 (398 active people), plus
    Tom and the service user directly. All 234 active people with a stored extension/embed login are
    covered. To check access, count members of the group too: assignments of the permission set alone
    show only two people.
  - Of 11 people who started a run in the past year, 9 have a Salesforce id in AIQ, 2 use the extension
    or an embed (so would have a sign-in).

Sign-in inside iframes (tested 2026-12-16, Chrome 158, Talk Track preview in a cross-site iframe, up to the
real QAFull login page; Salesforce's reply simulated):

- Plain iframe: works, the popup's result reaches the embedded page.
- Outer page sends `Cross-Origin-Opener-Policy: same-origin`: the popup opens and can finish, but loses
  its link to the iframe, and `window.open` returns null. Unknown whether logged-in Lightning sends it.
- Iframe with `sandbox` and no `allow-popups`: no popup. None of our embeds do this: checked the
  Salesforce components in QAFull (`surveyIFrame`, `talkTrackIFrame`, `dialerContactSurvey`,
  `talkTrackPopout`, ...) and the extension templates.
- So surveys must not depend on the popup's message. The signed embed link already says who the person
  is: after the popup, the survey asks the server whether that person has a sign-in. A null from
  `window.open` is then not proof of a blocked popup.
- The real Talk Track embed (`/talk-track/embed`) has no login; only its survey panel does.

Review 2026-12-17 (code on master, PROD replica):

- PROD: migration applied, client id/secret and sign-in key filled, one sign-in stored (Tom, 13:18 UTC). Not
  seen there yet: a token renewal, a calls-channel Sequencer run.
- Password grant left in code: `Sfdc.authenticate_user` (extension, survey and the unused `/talk-track/login`),
  `set_credentials` (survey routes, extension `validate_token`), and the service user's fallback when the client
  settings are empty.
- **Tokens in logs:** `update-contact` stores the whole request body, AIQ token included, in
  `sp_extension_log_data.raw_request` (2,239 of 5,511 bodies on 2026-12-17, 14:21–15:38 UTC; also in December
  2025). That token is the person's password under a key that is in the source. `/extension` stats return
  `raw_request` to anyone with View Extension Usage. Stop writing it now; the stored ones need a purge.
- Survey: the page carries the token in its HTML and sends it in URLs. A token that can't be read is ignored and
  the write goes out as the service user. Its expiry is never checked. Only `update-kdm` handles a refused login.
- `/talk-track/embed` also hands the stored password token to the page, though it only needs to know who it is.
- Login length: old tokens last ~55 h (the check adds the TTL twice), new ones ~28 h. Unchanged, the extension
  would ask for a sign-in daily instead of every second day. Decide before phase 7; raise `OVERLAP` with it.
- Email from the synced Salesforce user is safe: of 189 successful logins in 30 days, 175 match an active
  user's email, 13 match only an inactive user, 1 is unexplained.

Decided 2026-12-17 (Tomas):

- The log fix ships with the survey change. No purge of the tokens already logged.
- The extension switches over gradually: the server accepts the old password tokens and the new ones side by
  side, and `/aiq-extension/authenticate` stays until everyone has the new build. Hard stop: 2027-02-20.
- A sign-in lasts 30 days. Done in phase 7; raise `OVERLAP` in `services/sign_in_key.py` with it.

Survey design (phase 6):

- The signed link says who the person is. `act_as_person` uses their sign-in, else the password the extension
  stored, else the page asks for a sign-in; never the service user. No token in the page or in URLs.
- Any save answers `sign_in: true` when Salesforce refuses the login. The page shows the sign-in, then sends the
  same save again.
- The page asks `GET /survey/sign-in` every 2 s while the popup is open, so it works when the popup is cut off.
- `/sf-oauth/start?user_id=` refuses a sign-in by anyone but the person of the link.
- `/survey/authenticate` and `/talk-track/login` are gone; the Talk Track embed gets a token without a password.
- From the review: a save only touches the link's contact and that contact's company; a refused login is deleted
  only if no newer one has replaced it; the extension log keeps no signed links; the page stays blocked while a
  KDM or qualification save is resent.
- Local testing: surveys opened through the ngrok tunnel can't use the sign-in (callback not registered there).

Extension design (phase 7, 2026-12-17). Replaces the mechanism in 4.1:

- 3.5.5 offers only "Sign in with Salesforce" (Tomas). A password login from an older version survives the update
  and works until it expires or the person logs out. Older versions keep logging in with a password.
- The popup asks `GET /aiq-extension/sign-in-url` and opens it in a normal Chrome window, so an existing Salesforce
  session is used. The address comes from the server because only the registered one works, and the extension may
  talk to another one (ngrok).
- `/sf-oauth/callback` sends the login to the extension by its ID (`EXTENSION_ID`, the hash of the manifest's `key`)
  through `externally_connectable`, limited to `/sf-oauth/*`. No new Chrome permission. `background.js` stores it.
- People are identified by `sf_user.Username`: it is what they typed before, so logs, version and settings stay
  under the same name. In PROD it equals the email for 233 of 234 people; the last one has settings under it.
- `validate_token` takes both kinds. A new token carries the ID of the `sp_sf_oauth_token` row it was made for and
  works only while that row exists, so "Reset Salesforce token", which now deletes both kinds, ends it for good.
  Tokens made from a signed embed link carry none and are refused there.
- The extension stores the end of a Salesforce sign-in as `signInUntil`. Password logins keep `authUntil`, which the
  extension and the server both extend by `AUTH_TTL`.
- Sign-ins last 30 days (`SIGN_IN_TTL`); a routinely replaced key therefore works on for 31 days.
- A Salesforce user AIQ doesn't know yet is synced during the sign-in.

Rollout: server first. Then set the `VERSION` repository variable of the extension to 3.5.5 and build the zip. Setting
a person's version to 3.5.5 on the Versions tab makes an older install ask for the update.

Phases 1–4 have no user-visible effect. Phases 5–7 are the user-facing ones from section 4.

## 6. Verify before building

- Release Update present in PROD and QAFull (section 1), and the exact enforcement date.
- Does `launchWebAuthFlow` reuse the Chrome profile's Salesforce session? If not, people sign in
  to Salesforce once more in that window. Fallback without the `identity` permission: open a
  normal tab and let the background worker read the one-time code from the callback URL.
- Constraint: `manifest.json`'s `key` is not to be changed. The extension id is the hash of that
  field, so the redirect URL `https://lamfcmbibbjfokcjahklpalhfcenjmlg.chromiumapp.org/…` is fixed
  and can be registered up front (checked 2026-12-08: the id computed from the key equals the id
  of a locally loaded copy).
- Does adding the `identity` permission prompt or disable the extension on update for the way IT
  installs it? It carries no permission warning in Chrome's documentation, but confirm on one
  managed machine. The tab-based fallback above needs no new permission at all.
- Client credentials tokens work against `/services/apexrest/abstrakt-api` as the Run As user.
- Local development: the egress allowlist (`salesforce_egress.py`) and the gateway cover the
  token endpoint on the My Domain host; `login.salesforce.com` can then be dropped.
- Whether a Salesforce password change or the org's session policy revokes refresh tokens.
- Other consumers of the same connected app outside these repos (the Apex side, other vendors).

## 7. Open decisions

Product (PO / team):

1. **Sign-in lifetime.** Today ~55 h. Options: keep it; 30 days; until revoked. Longer is less
   friction and is what keeps sequencer jobs running as the person.
2. **Consent screen.** Pre-authorize in Salesforce (no screen, recommended) or let each person
   click "Allow" once.
3. **Embeds.** Accept the pop-up window, or drop per-person identity in embeds and write as the
   integration user (changes "last modified by" in Salesforce; not recommended).
4. **Rollout communication.** Everyone updates the extension and signs in again; pick a date and
   who announces it.

Technical / Salesforce admin:

5. ~~One app or two~~ — one app, "AIQ Integration" (3.4).
6. Client credentials vs JWT bearer for the integration user (3.1).
7. QAFull is done (3.4). PROD setup, and assigning "AIQ OAuth Access" to every extension user
   there, must precede the PROD rollout of each slice.
