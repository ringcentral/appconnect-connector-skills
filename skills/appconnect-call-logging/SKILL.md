---
name: appconnect-call-logging
description: >
  Implements call logging for an App Connect connector — createCallLog and
  updateCallLog (required), plus getCallLog, getLogFormatType, and
  upsertCallDisposition (optional) — plus log body format (plain text/HTML/Markdown)
  and the call-log deep-link URL. Use when the user needs calls written to the CRM as
  activities/notes/time entries, needs logs updated with recordings/transcripts after
  the fact, needs call disposition tracking, or asks about the log's rich-text format
  or deep-link URL, e.g. "implement call logging", "log calls as activities in Foo
  CRM", "add recording links after the call ends". For custom fields or linking a call
  to a matter/deal/ticket, run appconnect-custom-fields first — this skill only reads
  what that one defines. Usually runs after appconnect-contact-matching and
  appconnect-custom-fields via appconnect-build-connector.
---

# App Connect Call Logging

Required for every connector — this is the core value proposition of App Connect
(calls show up in the CRM automatically).

## The flow

A call arrives → the user or an auto-log rule triggers logging → core refreshes auth →
core composes the log body (if the connector declares a text/HTML/Markdown format via
`getLogFormatType`) → `createCallLog` is invoked → core stores a mapping from the
RingCentral call to the returned CRM log ID. Later, when recordings, AI notes, or a
finalized duration/outcome arrive, core calls `getCallLog` (to read the current CRM
state and avoid clobbering the user's own edits) followed by `updateCallLog`. See
`docs/developers/logging-calls.md` in the App Connect repo for the full sequence
including server-side logging (`isFromSSCL`) nuances.

**Custom fields and record associations are handled by `appconnect-custom-fields`, not
here.** If the target CRM needs a note-type/activity-type dropdown on the call-logging
page, or calls need to link to a matter/deal/ticket, run that skill first — it defines
the `page.callLog.additionalFields[]` entries and the `contactDependent`/
`accountDataKey` wiring. This skill's `createCallLog`/`updateCallLog` below just read
whatever ends up in `additionalSubmission`, keyed by the `const` that skill chose. If
`appconnect-custom-fields` hasn't run yet and the user asks for one of those things here,
say so and hand off rather than improvising the manifest field inline.

Before writing any code, work through Steps 1–2 below with the user — they determine the
log body format and deep-link URL that the interfaces in the last section actually rely
on.

## Step 1: Log body format — plain text, HTML, or Markdown?

Ask directly: does the CRM's note/activity field render HTML or Markdown, or does it
need plain text? A quick way to check without guessing: look at whether an existing
note/activity in the CRM's own web UI supports rich text (bold, bullet lists, links) —
if it does, confirm which markup its API actually expects for that formatting (HTML tags
vs. Markdown syntax aren't interchangeable, and CRMs vary).

Implement `getLogFormatType()` returning one of `LOG_DETAILS_FORMAT_TYPE.PLAIN_TEXT |
HTML | MARKDOWN` (confirm the exact constant import path against the scaffolded
template — a standalone project may expose `@app-connect/core/lib/constants`
differently than the monorepo does). Returning one of these three lets core assemble
`composedLogDetails` (call details, agent notes, AI summary — consistently formatted)
instead of the connector hand-building the string. Only skip this and compose the body
manually inside `createCallLog`/`updateCallLog` if the target format genuinely isn't one
of the three core supports.

## Step 2: Call-log deep link (`logPageUrl`)

A user who just logged a call will want to click through and see it in the CRM. Elicit
this the same way `appconnect-contact-matching` elicits `contactPageUrl`:

1. Ask the user to log a call in the CRM's own web UI (manually, if needed) and open the
   resulting activity/note/time-entry record.
2. Ask them to copy and paste that URL back.
3. Inspect it and propose a templated version substituting `{hostname}`, `{logId}`, and
   `{contactType}` (if the CRM has multiple contact types) for the parts that vary per
   record — e.g. Clio's shipped `https://{hostname}/nc/#/contacts/{contactId}/communications`
   or Pipedrive's `https://{hostname}/activities/{logId}`.
4. Show the proposed template back to the user for approval before writing it to the
   manifest's `logPageUrl` field — the same propose → confirm → write gate used
   elsewhere in these skills for high-stakes edits.

If a subdomain/tenant-scoped connector already established a `{hostname}` convention
during `appconnect-auth` (bare subdomain vs. fully-qualified host — check that skill's
PROGRESS.md note), reuse that convention rather than re-deriving it. The manifest's
`canOpenLogPage: true` opens `logPageUrl` for a logged call; `false` falls back to
`contactPageUrl` instead — confirm with the user which behavior is wanted.

There is no separate `callPopUrl` manifest property despite it being referenced in some
older internal notes — the shipped schema and every current connector's manifest only
define `contactPageUrl` and `logPageUrl`. Use `logPageUrl` here.

## Interfaces

**`createCallLog({ user, contactInfo, authHeader, callLog, note, additionalSubmission, aiNote, transcript, recordingLink, voicemailLink, ringSenseTranscript, ringSenseSummary, ringSenseBulletedSummary, ringSenseLink, composedLogDetails, hashedAccountId, isFromSSCL, proxyConfig })` — required**
Create the CRM activity/note/time-entry for the call. Returns `{ logId, returnMessage?,
extraDataTracking? }` — a missing `logId` is treated as failure. Read any custom fields
defined by `appconnect-custom-fields` out of `additionalSubmission`, keyed by the
manifest field's `const` (e.g. `additionalSubmission.matters`,
`additionalSubmission.noteActions`).

**`updateCallLog({ user, existingCallLog, existingCallLogDetails, authHeader, recordingLink, recordingDownloadLink, voicemailLink, subject, note, startTime, duration, result, aiNote, transcript, legs, ringSenseTranscript, ringSenseSummary, ringSenseBulletedSummary, ringSenseLink, additionalSubmission, composedLogDetails, hashedAccountId, isFromSSCL, proxyConfig })` — required**
Update a previously-created log with new data (recording link, finalized AI notes,
user-edited fields). `existingCallLog.thirdPartyLogId` is the CRM's own log ID — no need
to return it again. Use `existingCallLogDetails` (populated from `getCallLog`'s
`fullLogResponse`, if implemented) to merge rather than overwrite fields the CRM user
may have edited directly.

**`getCallLog({ user, telephonySessionId, callLogId, contactId, authHeader, proxyConfig })` — recommended**
Fetch the current state of a previously-created log. Returns
`{ callLogInfo: { subject, note, fullBody, fullLogResponse, contactName?, dispositions? }, returnMessage?, extraDataTracking? }`.
`fullLogResponse` is passed back into `updateCallLog` as `existingCallLogDetails` — this
is what makes merge-not-clobber possible.

**`getLogFormatType(platform, proxyConfig)` — recommended**
Covered in Step 3. Returns a `LOG_DETAILS_FORMAT_TYPE` constant, or omit/return something
else to compose the body manually.

**`upsertCallDisposition({ user, existingCallLog, authHeader, dispositions, proxyConfig })` — optional**
Returns `{ logId, returnMessage?, extraDataTracking? }` (truthy `logId` = success). Only
one shipped connector implements this today — Clio — and its actual behavior is
narrower than the interface name suggests: it re-applies the record-association field
(`dispositions.matters`) onto the already-created log via a PATCH, rather than writing a
separate call-outcome object. Before implementing, confirm directly with the user (and
against the current hosted `interfaces/upsertCallDisposition.md` page — the doc's stated
intent should take precedence over this one shipped example if they disagree) whether
"disposition" here means (a) letting the user change which matter/deal/ticket a call is
linked to after the fact, or (b) a genuine outcome/status code (e.g. "Interested," "No
answer," "Follow up") tracked as its own field or record. Only implement it if the target
CRM's API actually supports one of these; otherwise skip it and rely on
`createCallLog`/`updateCallLog` alone.

## Reference patterns

- `src/connectors/clio`: reads `additionalSubmission.matters` in `createCallLog` to set
  `data.matter.id` on the communication, and is the one shipped `upsertCallDisposition`
  example (PATCHes the same matter association back onto an existing log).
- `src/connectors/pipedrive`: reads `additionalSubmission.deals`/`.leads` in
  `createCallLog` for record association.
- See `appconnect-custom-fields`'s Reference patterns for how those `additionalSubmission`
  keys get defined in the manifest in the first place (Bullhorn's account-wide
  `noteActions` cache, Clio's `matters`, Pipedrive's `resolveActivityType()`).

## Notes

- Don't invent request/response field names from memory — confirm current names against
  `docs/developers/interfaces/createCallLog.md`, `updateCallLog.md`, `getCallLog.md`, and
  `getLogFormatType.md` before implementing, and cross-check
  `upsertCallDisposition.md` if disposition tracking is in scope. `accountDataKey` /
  `accountDataProperty` are the one exception — they're real (see Bullhorn) but not in
  the hosted docs, so go to source instead.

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
