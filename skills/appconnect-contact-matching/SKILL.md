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

### Ask before probing

Don't treat exact-vs-fuzzy matching as purely something to discover empirically — ask
the user directly, before implementation, whether they already know how the target
CRM's phone search behaves: "Does [CRM]'s contact search match only the exact stored
format, or does it normalize/fuzzy-match phone numbers?" Many CRMs (Zendesk included) do
strict literal/exact-match phone search rather than fuzzy matching, and the user or the
CRM's own docs may already know this — go straight to the exact-match pattern below if
so. Treat the empirical probe below as confirmation, or as the fallback when the user
isn't sure, not as the only source of truth.

### Probe empirically, once auth works

Don't guess exact-vs-fuzzy from the API docs alone — confirm it against the real API,
right after appconnect-auth produces a working `authHeader`/`getUserInfo`, before
writing real `findContact` logic.

**This probe requires a live connection to the target CRM** — and often a working local
dev server — both typically outside this agent's own sandboxed environment (no route to
the user's local dev server, no valid OAuth token, no access to the CRM's own sandbox).
If the user opts for the live probe, say upfront that they'll need to run the actual API
calls themselves (e.g. via `appconnect-local-testing`, or by hitting the endpoint
directly), and proceed with best-documented behavior — CRM docs, known patterns from
similar APIs — in the meantime rather than blocking on it.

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

## What does this CRM call a contact?

Before implementing `findContact`/`findContactWithName`/`createContact`, ask what
vocabulary the target CRM itself uses for its contact-equivalent record — don't default
to borrowed terminology from another connector (e.g. Bullhorn's "candidate" leaking into
an unrelated connector's variable names). Two questions, not one:

- Does this CRM expose multiple, structurally different contact-like resources behind
  separate API endpoints (Bullhorn's `candidate` vs. `client`, for example)? If so, this
  is a structural distinction, not just vocabulary — the code genuinely needs separate
  logic paths, and those paths should use the CRM's real names since they map to
  different endpoints/schemas.
- What does the CRM call its single contact-equivalent record, if there's only one? Use
  that name for manifest titles/descriptions and `returnMessage`/UI copy only.

Keep internal code identifiers, comments, and variable names generic/abstract
(`contact`, `matchedRecord`, and so on) regardless of the CRM's own vocabulary — that's
what keeps generated code consistent and reusable across connectors. Reserve
CRM-specific naming in code only where the distinction is structural (the Bullhorn
candidate/client case above), not cosmetic.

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

`contactDependent`/`contactTypeDependent` fields are undocumented in the shipped `.d.ts`
types — `PageField` is a loose `[key: string]: JsonValue | undefined` interface, so
these fields type-check but give zero IDE guidance. The hosted docs
(`developers/manifest-pages/` and `developers/associating-records/`) are the only
authoritative source. Before implementing any manifest field beyond the basics here,
delegate a fetch of the relevant hosted-docs page to a subagent and ask it to report back
only the condensed schema — these pages are large enough to blow the context budget if
read directly inline.

## Screen-pop / call-pop URL (`contactPageUrl`)

A user who just matched a caller to a CRM record will naturally want to click through to
it — cover this alongside contact matching rather than leaving it undiscovered. Elicit it
explicitly:

1. Ask the user to open a contact/record in the CRM's own web UI.
2. Ask them to copy and paste that URL back.
3. Inspect the pasted URL and propose a templated version with `{hostname}` (or the
   connector's actual dynamic-environment token), `{contactId}`, and `{contactType}` (if
   the CRM has multiple contact types) substituted in as needed.
4. Show the proposed template back to the user for approval before writing it to the
   manifest's `contactPageUrl` field — the same propose → confirm → write gate used
   elsewhere in these skills for high-stakes edits.

When deducing the template, prefer matching the domain-construction convention already
established in the connector's own `auth` block (if OAuth/`getOauthInfo` is already
implemented) over re-deriving it independently — see appconnect-auth's `{hostname}`
convention comment/PROGRESS.md note. Copy-pasting a real URL and inferring the template
from it is far less error-prone than hand-writing one from memory, and directly avoids
reproducing the bare-subdomain-vs-fully-qualified-host bug class.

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
