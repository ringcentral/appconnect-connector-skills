---
name: app-connect-contact-matching
description: >
  Implements contact lookup for an App Connect connector — findContact (required),
  and optionally findContactWithName and createContact — including the
  contact-dependent additional-info pattern used to link calls to related records
  (deals, matters, opportunities, etc). Use when the user needs phone-number-to-contact
  matching, contact search by name, or contact creation from an unknown number, e.g.
  "implement findContact for my connector", "how do I look up contacts by phone", "link
  calls to the matter/deal a contact belongs to". Usually runs after app-connect-auth as
  part of a full build via app-connect-build-connector.
---

# App Connect Contact Matching

This is the interface that powers call pop and the phone-number → contact link that
every other logging interface depends on. Required for every connector.

## Interfaces

**`findContact({ user, authHeader, phoneNumber, ... })` — required**
Look up the target CRM for any contact matching `phoneNumber`. Returns
`{ successful, matchedContactInfo: [], returnMessage?, extraDataTracking? }`. Each
matched contact must include a `createdDate` (ISO 8601 or unix timestamp) — auto-logging
uses this to resolve which contact is "the" contact when a number matches more than one.
Append a synthetic option `{ id: 'createNewContact', name: 'Create new contact...',
isNewContact: true }` to offer contact creation in the UI — do **not** actually create a
contact inside `findContact` itself; that only happens if `createContact` is
subsequently called.

**`findContactWithName({ user, authHeader, name, ... })` — optional**
Same shape as `findContact` but keyed on a name search instead of phone number, for
manual "search contacts" in the UI. Implement if the target API supports name search and
the manifest sets `page.useContactSearch: true`.

**`createContact({ user, authHeader, phoneNumber, newContactName, ... })` — optional**
Creates a new contact in the target CRM for a previously-unmatched number, invoked when
the user picks the "create new contact" option surfaced by `findContact`.

## Associating calls with related records

If contacts in the target CRM have related records worth linking a call to (a legal
matter, a sales deal, an opportunity), surface those as `additionalInfo` on the matched
contact using `{ const: id, title: displayName, description?, status? }` entries. Mark
the corresponding manifest field `contactDependent: true` (or `contactTypeDependent:
true` if the available options vary by contact type) so the call-logging UI renders them
as a picker. The user's selection comes back to `createCallLog` as
`additionalSubmission` — that wiring belongs to app-connect-call-logging, but the data
originates here. See `docs/developers/associating-records.md` in the App Connect repo
for the full contract.

## Reference patterns

- `src/connectors/pipedrive`: straightforward phone search against `/v1/persons/search`
  (or v2 equivalent), no related-record complexity.
- `src/connectors/clio`: phone search, then for each match fetches related matters and
  relationships (paginating while a `next` cursor exists) to populate
  `additionalInfo.matters` — a good model for the related-records pattern above.
- `src/connectors/bullhorn`: contact-dependent fields keyed by manifest `const` names for
  multiple related entity types (candidates, leads, contacts).

## Notes

- Normalize phone numbers before searching (most connectors use a phone-number parsing
  library) — CRMs store numbers in inconsistent formats and a naive string match will
  under-match.
- Cache lookups where reasonable; `findContact` can be called frequently for the same
  number in a short window.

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
