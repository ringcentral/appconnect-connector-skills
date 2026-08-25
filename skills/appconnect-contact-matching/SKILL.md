---
name: appconnect-contact-matching
description: >
  Implements contact lookup for an App Connect connector — findContact (required),
  and optionally findContactWithName and createContact — including the
  contact-dependent additional-info pattern used to link calls to related records
  (deals, matters, opportunities, etc). Use when the user needs phone-number-to-contact
  matching, contact search by name, or contact creation from an unknown number, e.g.
  "implement findContact for my connector", "how do I look up contacts by phone", "link
  calls to the matter/deal a contact belongs to". Usually runs after appconnect-auth and
  appconnect-local-testing (once login is confirmed working from a real client) as part
  of a full build via appconnect-build-connector.
---

# App Connect Contact Matching

This is the interface that powers call pop and the phone-number → contact link that
every other logging interface depends on. Required for every connector.

## Determine whether the target API needs exact phone-number formatting

Resolve this **before** finalizing `findContact` — it changes the function's shape, and
guessing wrong here is one of the most common App Connect integration bugs (see
`docs/troubleshooting/contact-not-found.md` in the App Connect repo).

**The problem:** RingCentral always sends phone numbers to `findContact` in E.164 format
(`+15105551234`). Some CRM search APIs only match the exact string stored on the
record, so if a contact's number is stored as `(510) 555-1234` or `510.555.1234`, an
E.164 query returns nothing even though the contact exists. `docs/users/phone-number-formats.md`
lists Clio, Insightly, and NetSuite as CRMs known to exhibit this.

App Connect already has a mechanism for this, and it costs the connector nothing to
wire up: a core-level "advanced" user setting (under the client's Contacts settings)
lets a user list comma-separated alternate formats using `#`/`*` as digit placeholders
(e.g. `(###) ###-####`). Core passes whatever the user configured into **every**
`findContact` call as `overridingFormat` automatically — there's no manifest field to
add for this. The connector's job is just to decide whether it needs to use that
parameter, and if so, implement the search loop.

### Probe empirically, once auth works

Don't guess exact-vs-fuzzy from the API docs alone — confirm it against the real API,
right after appconnect-auth produces a working `authHeader`/`getUserInfo`, before
writing real `findContact` logic.

Drive the probe through the connector's own callbacks rather than ad-hoc curl/UI steps
where possible — it doubles as an early smoke test of `createContact` and the code isn't
wasted even if contact creation ends up out of scope for the final UI:

1. **Implement a minimal `createContact` first** (see Interfaces below), before
   finalizing `findContact`. Build it now purely to drive this probe if it needs to —
   even a version that's never wired into the manifest is worth having for this step.
   - If the target API genuinely has no contact-creation endpoint, fall back to creating
     the test contact directly in the CRM's web UI or with a one-off authenticated API
     call instead. Record the exact string you entered either way.
2. **Call the real `createContact` callback** with a phone number expressed in a format
   you fully control and that's unlikely to match anything the CRM's own auto-formatting
   would produce — the raw E.164 string (`+15105551234`) or digits-only
   (`15105551234`) both work well. Controlling the exact stored string matters: it
   removes any ambiguity about whether a later mismatch comes from the CRM's own storage
   normalization or from its search behavior.
3. **Query the CRM's contact-search endpoint** (the same one `findContact` will call —
   call `findContact` directly if a rough first draft already exists, otherwise hit the
   endpoint one-off) with several different representations of that same number: the
   exact string just submitted, E.164 (`+15105551234`), digits-only (`5105551234` /
   `15105551234`), and one or two common local formats (`(510) 555-1234`,
   `510-555-1234`, `510.555.1234`).
4. **Compare results.** If only the exact string used to create the contact returns a
   match, the API does strict exact-match search and needs the alternate-format loop
   below. If a differently-formatted query also matches, the API normalizes/fuzzy-matches
   internally and the loop isn't required.
5. **Clean up.** If the API supports deleting/archiving the probe contact, do so once the
   comparison is done so a throwaway test record doesn't linger in the user's CRM. If
   deletion isn't available (or wasn't implemented), tell the user a test contact remains
   and where to find it.

Report the result to the user before proceeding — it determines which of the two
patterns below `findContact` should follow.

### If the API requires exact matching

Follow the pattern used by `src/connectors/clio`, `src/connectors/insightly`, and
`src/connectors/netsuite` in the App Connect repo (all three are listed as known-affected
in `docs/users/phone-number-formats.md`):

1. Always include the raw E.164 number as one query candidate.
2. If `overridingFormat` is a non-empty comma-separated string, for each format: strip
   the E.164 number's country code to get its significant digits, then substitute those
   digits one-by-one into each `#`/`*` placeholder in the format string, left to right.
3. Query the CRM once per candidate and merge/dedupe results by contact ID — don't stop
   at the first hit. Clio's implementation queries every candidate rather than stopping
   early, so a contact stored in an unexpected format still turns up.

```javascript
// modeled on src/connectors/clio/index.ts and src/connectors/insightly/index.ts
const { parsePhoneNumber } = require('awesome-phonenumber');

const numberToQueryArray = [phoneNumber.replace(' ', '+')]; // raw E.164 first
if (overridingFormat) {
  for (const format of overridingFormat.split(',')) {
    const parsed = parsePhoneNumber(phoneNumber.replace(' ', '+'));
    if (parsed.valid) {
      let formatted = format;
      for (const digit of parsed.number.significant) {
        formatted = formatted.replace(/[*#]/, digit);
      }
      numberToQueryArray.push(formatted);
    }
  }
}
// query the CRM once per candidate in numberToQueryArray, merging/deduping matches by id
```

If probing confirms the target CRM is affected, ask the user whether they'd like it
added to `docs/users/phone-number-formats.md`'s "CRMs known to exhibit this problem"
list in the App Connect repo — that's an allowed `docs/*` edit, but confirm first since
it's a shared doc beyond this connector's own project.

### If the API normalizes/fuzzy-matches

Implement a single best-effort query — strip formatting and search on digits (or pass
the E.164 number directly if the API accepts it) — and still accept `overridingFormat`
in the function signature for interface-contract compliance, even though the loop
degenerates to one iteration when it's empty. `src/connectors/netsuite` is a good
example of this hybrid: when `overridingFormat` is empty it falls back to a
`REGEXP_REPLACE(...) LIKE` query against stripped digits (see
`buildContactSearchCondition` in `src/connectors/netsuite/index.ts`) instead of the
exact-match loop.

## Interfaces

**`findContact({ user, authHeader, phoneNumber, overridingFormat, isExtension, ... })` — required**
Look up the target CRM for any contact matching `phoneNumber`, using the
exact-vs-fuzzy-matching decision above to decide whether `overridingFormat` needs to
drive a multi-candidate search loop. Returns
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
the user picks the "create new contact" option surfaced by `findContact`. Even when this
ends up out of scope for the final connector's UI, build a minimal version of it first —
the empirical probe above uses it to create a controlled test contact before `findContact`
is finalized.

## Associating calls with related records

If contacts in the target CRM have related records worth linking a call to (a legal
matter, a sales deal, an opportunity), surface those as `additionalInfo` on the matched
contact using `{ const: id, title: displayName, description?, status? }` entries. Mark
the corresponding manifest field `contactDependent: true` (or `contactTypeDependent:
true` if the available options vary by contact type) so the call-logging UI renders them
as a picker. The user's selection comes back to `createCallLog` as
`additionalSubmission` — that wiring belongs to appconnect-call-logging, but the data
originates here. See `docs/developers/associating-records.md` in the App Connect repo
for the full contract.

## Reference patterns

- `src/connectors/pipedrive`: straightforward phone search against `/v1/persons/search`
  (or v2 equivalent), no related-record complexity, no format-loop (fuzzy-enough API).
- `src/connectors/clio`: exact-match API — uses the alternate-format loop above, then
  for each match fetches related matters and relationships (paginating while a `next`
  cursor exists) to populate `additionalInfo.matters` — a good model for both the
  format-loop and the related-records pattern above.
- `src/connectors/insightly`: exact-match API — same format-loop pattern, simpler
  contact shape than Clio (no related-record fetch).
- `src/connectors/netsuite`: exact-match-when-configured, fuzzy-fallback-otherwise — see
  `buildContactSearchCondition` for the hybrid `LIKE` vs `=` query construction.
- `src/connectors/bullhorn`: contact-dependent fields keyed by manifest `const` names for
  multiple related entity types (candidates, leads, contacts).

## Notes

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
appconnect-build-connector), skip this section entirely.
