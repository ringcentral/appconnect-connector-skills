---
name: app-connect-auth
description: >
  Implements authentication for an App Connect connector — collects client IDs/secrets
  or API key fields, sets up the manifest's auth block, and implements the auth-related
  interfaces (getAuthType, getOauthInfo, getBasicAuth, getUserInfo, refreshUserInfo,
  unAuthorize, authValidation, checkAndRefreshAccessToken, getManagedAuthOptions). Use
  when the user needs to wire up login/OAuth/API-key auth for a connector, says things
  like "set up auth for my connector", "add OAuth to Foo", "the CRM uses an API key, how
  do I collect that", or "make this admin-managed". Usually run right after
  app-connect-setup as part of a full build via app-connect-build-connector.
---

# App Connect Auth

Auth is the one piece every other interface depends on — get the type and credential
flow right before moving on to contact matching or call logging.

## Step 1: Confirm auth type and shape

Ask (or confirm what was already decided during setup):

- **OAuth 2.0** vs **static API key/credentials** (username+password, API token, tenant
  ID, etc.) vs **session-token exchange** (login call returns a short-lived session
  token that must be validated/refreshed per request — e.g. Bullhorn's `BhRestToken`
  pattern; this needs `authValidation` in addition to the base auth functions).
- **Scope of credential management**: does every end user authenticate individually, or
  does one admin configure shared credentials once (**admin-managed auth**)? Admin-managed
  can apply to OAuth (shared client id/secret) or to API-key fields (shared values at
  account or user scope).
- If OAuth: authorization URL, token URL, scopes, and whether the target API is
  region-specific (different base URLs/credentials per region — Clio is a real example
  of this).
- If API key: exactly which fields the login form needs (API key, username, password,
  subdomain/hostname, tenant/dealer ID, etc.) and which of those, if any, should be
  admin-managed rather than entered per user.

## Step 2: Environment variables

Collect and document credentials as environment variables — never hardcode them in
connector source. Naming convention should match whatever the target repo already uses
for other connectors (check a sibling connector or `docs/developers/auth.md` rather than
inventing a new convention) — historically this looks like
`<CONNECTOR>_CLIENT_ID` / `<CONNECTOR>_CLIENT_SECRET` / `<CONNECTOR>_ACCESS_TOKEN_URI` /
`<CONNECTOR>_REDIRECT_URI` for OAuth. Confirm the exact names in use before finalizing.

## Step 3: Manifest auth block

Set `auth.type` to `oauth` or `apiKey`. For OAuth, fill `auth.oauth` (URL, clientId,
redirectUri, scope). For API key, build `auth.apiKey.page.content[]` describing each
login field. For admin-managed fields, mark them `managed: true` with `managedScope:
"account"` or `"user"`, and `managedFieldType: "input"` or `"dynamic"` — dynamic managed
fields need `getManagedAuthOptions` (see app-connect-settings-admin, which owns that
interface) to supply the searchable choices. Verify current field names against
`docs/developers/manifest.md` before writing — auth manifest schema is one of the more
detail-sensitive parts of the platform.

## Step 4: Implement the interfaces

Required for every connector:

- `getAuthType()` → returns `'oauth'` or `'apiKey'`.
- `getOauthInfo({ hostname, isFromMCP })` (OAuth) or `getBasicAuth({ additionalInfo })`
  (API key) → returns the credentials/endpoints needed to authenticate.
- `getUserInfo({ authHeader, hostname, additionalInfo })` → calls the target API's
  "who am I" / current-user endpoint, returns
  `{ successful, platformUserInfo: { id, name, timezoneName, timezoneOffset, platformAdditionalInfo }, returnMessage? }`.
  Convention: suffix the returned `id` with `-<connectorname>` (e.g. `12345-zendesk`) so
  IDs can't collide across connectors sharing the same core.

Recommended:

- `unAuthorize({ user })` → revokes/clears tokens on logout.
- `refreshUserInfo({ user, authHeader })` → re-fetches user info after reconnect.

Only if the target API needs it:

- `authValidation({ user })` → validates a session-level token before each request; pair
  with retry-on-expiry logic (see Bullhorn's `BhRestToken` pattern for a real example of
  this in `src/connectors/bullhorn` in the App Connect repo).
- `checkAndRefreshAccessToken(oauthApp, user, tokenLockTimeout)` → for OAuth token
  refresh when the default refresh flow isn't sufficient.
- `getOverridingOAuthOption({ code, oauthInfo })` → only for non-standard OAuth flows.

## Reference patterns

Look at `src/connectors/pipedrive` (simple single-region OAuth), `src/connectors/clio`
(region-specific OAuth, admin-managed option), and `src/connectors/bullhorn` (session
token + `authValidation` + auto-refresh-on-401) in the App Connect repo for concrete,
working implementations to model against — don't write auth logic from first principles
if a close analog already exists.

## Handoff

Confirm `getUserInfo` returns a working user object (id, name, timezone) before moving
on — every downstream interface receives `user` and assumes this shape is correct.
