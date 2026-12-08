---
kind: spec
status: draft
area: infra
updated: 2026-12-08
repos: [udab-server, abstrakt-intelligence-extension, udab-client]
summary: "Off the SF username-password grant before 2027-02-20: client credentials for jobs, Salesforce sign-in for people."
---

# Salesforce auth modernization — off the username-password grant

Status: DRAFT (2026-12-08) — analysis and proposal; nothing built. The user-facing parts
(sections 4 and 7) need product sign-off before any of slices 2–3 start.
Server branch: `salesforce-auth-modernization`.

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

## 5. Slices

Ordered by risk to the deadline, each shippable alone.

1. **Integration user on client credentials.** Server only, no user impact, covers all 53 job and
   route call sites. Blocked on the "AIQ Integration" app. Ship and soak first.
2. **Server sign-in flow + dual-format tokens.** `/sf-oauth/*`, refresh-token storage, `Sfdc`
   user mode, `validate_token` and the survey/sequencer readers accept both the old
   password-bearing token and the new one. No user impact yet.
3. **Extension shell with "Sign in with Salesforce".** Released while the old popup still works,
   so people can update at their own pace before the deadline.
4. **Embeds.** Replace the two inline forms.
5. **Cutover and cleanup** (before 2027-02-20): remove `authenticate_user`, the password
   endpoints, `set_credentials`; delete every old `sp_user_token` row (they hold passwords);
   delete the four settings; remove the consumer key/secret constants and rotate the old secret.

Slice 1 alone keeps the back office running past the deadline; slices 2–4 keep people working.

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

5. One app or two (3.3).
6. Client credentials vs JWT bearer for the integration user (3.1).
7. Who creates the apps in PROD and QAFull, and when — slice 1 cannot start without it.
