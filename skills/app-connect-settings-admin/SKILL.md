---
name: app-connect-settings-admin
description: >
  Implements custom user/admin settings and server-side (admin-level) call logging for
  an App Connect connector — manifest settings sections, onUpdateUserSettings,
  getLicenseStatus, getUserList, getServerLoggingSettings, updateServerLoggingSettings,
  and getManagedAuthOptions for dynamic managed-auth fields. Use when the user needs
  configurable per-user or per-account settings, admin-driven server-side call logging,
  or a searchable admin-managed auth field, e.g. "add a setting to toggle X", "let admins
  turn on server-side logging for the whole team", "make the dealer ID field searchable
  for admins". Optional — only run this as part of a full build via
  app-connect-build-connector if the user selected these features in scope.
---

# App Connect Settings & Admin Features

Optional, and somewhat of a grab-bag — these interfaces share a theme (admin/account-level
configuration) more than a single interface signature.

## Custom settings

Settings live under `platforms.<name>.settings[]` in the manifest as sections
containing items of type `inputField`, `boolean`, `option` (single or multi-select
checkbox), or `warning`. Visible to end users by default unless the item sets
`visibleToUsers: false` (admin-only). Read a setting's current value at runtime via
`user.userSettings?.<settingId>?.value`, and reference it in URL templates
(`contactPageUrl`, `logPageUrl`) with `{settingId}` tokens. Implement
`onUpdateUserSettings({ user, userSettings, updatedSettings })` if a settings change
needs validation or a side effect (e.g. re-fetching data when a hostname setting
changes). See `docs/developers/custom-settings.md` in the App Connect repo for the full
schema.

## Server-side logging (admin-driven)

For connectors that support an admin configuring call logging centrally rather than
per-user:

- **`getLicenseStatus({ user, ... })`** — check whether the account has access to
  server-side logging (often tied to a paid tier or admin role).
- **`getUserList({ user, authHeader, ... })`** — list CRM users, used for admin-driven
  user mapping (matching RingEX extensions to CRM user accounts).
- **`getServerLoggingSettings({ user, ... })` / `updateServerLoggingSettings({ user, settings, ... })`**
  — read and persist the server-side logging configuration itself (target CRM object
  type, field mappings, whether to use the admin's own token vs individual user tokens).

## Dynamic managed-auth options

If app-connect-auth set up a managed API-key field with `managedFieldType: "dynamic"`
(user-scoped managed values that need to be looked up rather than typed, e.g. picking
from a list of dealer IDs), implement:

- **`getManagedAuthOptions({ user, additionalInfo })`** — returns the searchable list of
  choices for that field.

This interface is listed under auth in the platform docs but is implemented here since
it's really a settings-admin concern (an admin curating a list) more than a core
authentication concern.

## Notes

- Confirm exact manifest field names and interface signatures against
  `docs/developers/custom-settings.md` and the corresponding
  `docs/developers/interfaces/*.md` files — this area has more manifest-schema surface
  area than code, so getting the JSON shape right matters more than the implementation
  logic.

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
