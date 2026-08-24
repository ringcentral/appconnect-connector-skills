---
name: app-connect-auth
description: >
  Implements authentication for a standalone App Connect code connector — starting from
  the target CRM's OpenAPI spec (or, failing that, docs/direct questions) to determine
  OAuth vs static-credential auth, collecting the needed secrets into a git-ignored
  `.env`, wiring the manifest's auth block, implementing the auth interfaces
  (getAuthType, getOauthInfo, getBasicAuth, getUserInfo, refreshUserInfo, unAuthorize,
  authValidation, checkAndRefreshAccessToken, getManagedAuthOptions), and adding an auth
  test. Use when the user needs to wire up login/OAuth/API-key auth for a connector,
  says things like "set up auth for my connector", "add OAuth to Foo", "the CRM uses an
  API key, how do I collect that", or "make this admin-managed". Usually run right after
  app-connect-setup as part of a full build via app-connect-build-connector.
---

# App Connect Auth

Auth is the one piece every other interface depends on — get the type and credential
flow right before moving on to contact matching or call logging.

## Step 1: Get the OpenAPI spec (first question)

Before asking the user anything about auth type, ask if they can provide the target
CRM/API's OpenAPI (or Swagger) spec — a file or a URL to one.

If provided, parse it for auth signals before asking the user anything further:

- `components.securitySchemes` (OpenAPI 3) or `securityDefinitions` (Swagger 2) — look
  for `type: oauth2` (and which flow: `authorizationCode`, `clientCredentials`, etc.),
  `type: apiKey` (and `in: header`/`in: query` plus the exact key `name`), or
  `type: http` with `scheme: basic`/`bearer`.
- If `oauth2`: note the `authorizationUrl`, `tokenUrl`, and `scopes` — these map
  directly to the manifest's `auth.oauth` fields.
- If `apiKey`/`http basic`/`http bearer`: note the exact header name and scheme — this
  is what `getBasicAuth` will need to reconstruct later.

Summarize what the spec implies and confirm it with the user rather than silently
trusting the parse — specs are sometimes incomplete or describe more auth methods than
the API actually supports in practice.

## Step 2: No spec available

If the user can't provide a spec, say plainly that this makes the job harder, then:

1. Try searching online for the CRM's developer/API documentation as a substitute for
   the missing spec.
2. If that doesn't resolve it, ask the user directly: does the CRM/API use **OAuth** or
   **static credentials** (API key, username+password, tenant ID, etc.)?
3. Either way, still inspect whatever docs are available (spec, online docs, or
   whatever the user can paste in) to pin down the *exact* fields needed — which
   specific static credentials the login form must collect, and, for the manifest, the
   exact HTTP header name and scheme those credentials get sent with. Guessing this
   wrong means the manifest and the code disagree with the live API.

## Step 3: Confirm scope and shape

Once the auth type is known, confirm (don't assume):

- **Session-token exchange** on top of either OAuth or static credentials — a login
  call returns a short-lived session token that must be validated/refreshed per
  request (e.g. Bullhorn's `BhRestToken` pattern). This needs `authValidation` in
  addition to the base auth functions.
- **Scope of credential management**: does every end user authenticate individually, or
  does one admin configure shared credentials once (**admin-managed auth**)?
  Admin-managed can apply to OAuth (shared client id/secret) or to API-key fields
  (shared values at account or user scope).
- If OAuth and the target API is region-specific (different base URLs/credentials per
  region — Clio is a real example of this in the bundled repo), note that now.

## Step 4: Collect secrets into `.env`

As soon as concrete secrets are needed (OAuth client id/secret, or a static API
key/token used for local testing), create or update the project's `.env` file with
them as environment variables — never hardcode them in connector source. This is the
same `.env` app-connect-setup already git-ignored and stubbed out; this step is where
it actually gets filled in.

- Naming convention should match whatever the target repo already uses for other
  connectors (check a sibling connector or `docs/developers/auth.md` rather than
  inventing a new convention) — historically this looks like
  `<CONNECTOR>_CLIENT_ID` / `<CONNECTOR>_CLIENT_SECRET` / `<CONNECTOR>_ACCESS_TOKEN_URI` /
  `<CONNECTOR>_REDIRECT_URI` for OAuth.
- Confirm `.env` is git-ignored (app-connect-setup should have already handled this —
  double check rather than assume) but present locally so auth can actually be
  exercised end-to-end during development.
- This local `.env` is separate from the deployed-secrets configuration described in
  `docs/developers/deploy.md` — that's for the App Connect server deployment itself,
  not this connector project's local dev secrets. Don't conflate the two or point the
  user at deploy docs for local dev setup.

## Step 5: Manifest auth block

Set `auth.type` to `oauth` or `apiKey`. For OAuth, fill `auth.oauth` (URL, clientId,
redirectUri, scope) using the values pulled from the spec/`.env` in the steps above.
For API key, build `auth.apiKey.page.content[]` describing each login field. For
admin-managed fields, mark them `managed: true` with `managedScope: "account"` or
`"user"`, and `managedFieldType: "input"` or `"dynamic"` — dynamic managed fields need
`getManagedAuthOptions` (see app-connect-settings-admin, which owns that interface) to
supply the searchable choices. Verify current field names against
`docs/developers/manifest.md` before writing — auth manifest schema is one of the more
detail-sensitive parts of the platform.

## Step 6: Implement the interfaces

Required for every connector:

- `getAuthType()` → returns `'oauth'` or `'apiKey'`.
- `getOauthInfo({ hostname, isFromMCP })` (OAuth) or `getBasicAuth({ additionalInfo })`
  (API key) → returns the credentials/endpoints needed to authenticate.
- `getUserInfo({ authHeader, hostname, additionalInfo })` → calls the target API's
  "who am I" / current-user endpoint, returns
  `{ successful, platformUserInfo: { id, name, timezoneName, timezoneOffset, platformAdditionalInfo }, returnMessage? }`.
  Convention: suffix the returned `id` with `-<connectorname>` (e.g. `12345-zendesk`) so
  IDs can't collide across connectors sharing the same core.

For API-key/basic-auth connectors specifically, the credential still has to be injected
into every outgoing HTTP request — this is the part that's easy to get subtly wrong.
`getBasicAuth` builds the encoded credential; every request handler then has to attach
it under the *exact* header name/scheme the API expects (from Step 1/2). Two real,
verified examples from the bundled repo:

```javascript
// src/connectors/insightly/index.ts
function getAuthType() { return 'apiKey'; }
function getBasicAuth({ apiKey }) {
  return Buffer.from(`${apiKey}:`).toString('base64');
}
// ...then on every outgoing request:
headers: { 'Authorization': authHeader }
```

```javascript
// src/connectors/redtail/index.ts
function getAuthType() { return 'apiKey'; }
function getBasicAuth({ apiKey }) {
  return Buffer.from(`${apiKey}`).toString('base64');
}
```

Note the encoding differs slightly between the two (trailing colon vs none) — this is
exactly the kind of detail that has to come from the target API's actual docs/spec, not
be copied blindly from either example. Confirm the header name (`Authorization` is
common but not universal), the scheme (`Basic ` prefix vs raw token vs custom scheme),
and the encoding before writing `getBasicAuth`.

Recommended:

- `unAuthorize({ user })` → revokes/clears tokens on logout.
- `refreshUserInfo({ user, authHeader })` → re-fetches user info after reconnect.

Only if the target API needs it:

- `authValidation({ user })` → validates a session-level token before each request; pair
  with retry-on-expiry logic (see Bullhorn's `BhRestToken` pattern in
  `src/connectors/bullhorn` in the App Connect repo for a real example).
- `checkAndRefreshAccessToken(oauthApp, user, tokenLockTimeout)` → for OAuth token
  refresh when the default refresh flow isn't sufficient.
- `getOverridingOAuthOption({ code, oauthInfo })` → only for non-standard OAuth flows.

## Step 7: Add an auth test

The standalone template (`packages/template`) doesn't ship an auth-specific automated
test today — only a generic server health-check test — so this is a new test to add,
not an existing pattern to copy. Add a Jest test (the repo already uses Jest 29)
alongside the connector code that:

- Mocks the target API's token endpoint (OAuth) or "who am I" endpoint (API key) with
  `nock` or an equivalent HTTP mock, rather than hitting the real API.
- Asserts `getAuthType()` returns the expected value.
- For OAuth: asserts `getOauthInfo` returns the right authorization/token URLs and that
  `checkAndRefreshAccessToken` (if implemented) refreshes correctly against a mocked
  expired-token response.
- For API key: asserts `getBasicAuth` encodes the credential correctly, and that
  `getUserInfo` sends the expected header/scheme and correctly maps a mocked response
  into `platformUserInfo`.

## Reference patterns

Look at `src/connectors/pipedrive` (OAuth) and `src/connectors/clio` (region-specific
OAuth, admin-managed option) for OAuth; `src/connectors/insightly` and
`src/connectors/redtail` for API-key/basic-auth with header injection; and
`src/connectors/bullhorn` (session token + `authValidation` + auto-refresh-on-401) — all
in the App Connect repo — for concrete, working implementations to model against. Don't
write auth logic from first principles if a close analog already exists.

## Handoff

Confirm `getUserInfo` returns a working user object (id, name, timezone) before moving
on — every downstream interface receives `user` and assumes this shape is correct.

## Progress tracking

If `PROGRESS.md` exists in the project root, update it now that this step is complete:

1. Mark this skill's line `[x]` under `## Plan`.
2. Add a dated entry under `## Completed steps` summarizing what was actually built.
3. Find the next unchecked, non-skipped item in `## Plan` and set `## Status` to
   `Ready for '<that skill>' step` — or, if this was the last item, `Build complete`.
4. If something surfaced during this step that needs to be resolved before downstream
   skills can proceed safely (a missing field, an ambiguous API response, a manifest
   conflict), list it under `## Issues` instead, and set `## Status` to
   `Blocked after '<this skill>' step — see Issues below`.

Then stop: summarize what was built, show the updated `## Status` line, and ask the
user whether to proceed to the next step. Don't chain directly into the next skill —
pausing here keeps token/cost burn visible and under the user's control. If
`PROGRESS.md` doesn't exist (this skill is being run standalone, outside
app-connect-build-connector), skip this section entirely.
