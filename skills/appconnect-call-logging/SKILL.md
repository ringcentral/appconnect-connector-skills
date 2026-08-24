---
name: appconnect-call-logging
description: >
  Implements call logging for an App Connect connector — createCallLog and
  updateCallLog (required), plus getCallLog, getLogFormatType, and
  upsertCallDisposition (recommended/optional). Use when the user needs calls written
  to the CRM as activities/notes/time entries, needs call logs updated with recordings
  or transcripts after the fact, or needs call disposition tracking, e.g. "implement
  call logging for my connector", "log calls as activities in Foo CRM", "add recording
  links to the call log after the call ends". Usually runs after
  appconnect-contact-matching as part of a full build via appconnect-build-connector.
---

# App Connect Call Logging

Required for every connector — this is the core value proposition of App Connect
(calls show up in the CRM automatically).

## The flow

A call arrives → the user or an auto-log rule triggers logging → core refreshes auth →
core composes the log body (if the connector declares a text/plain/html/markdown format
via `getLogFormatType`) → `createCallLog` is invoked → core stores a mapping from the
RingCentral call to the returned CRM log ID. Later, when recordings, AI notes, or a
finalized duration/outcome arrive, core calls `getCallLog` (to read the current CRM
state and avoid clobbering the user's own edits) followed by `updateCallLog`. See
`docs/developers/logging-calls.md` in the App Connect repo for the full sequence
including server-side logging (`isFromSSCL`) nuances.

## Interfaces

**`createCallLog({ user, contactInfo, authHeader, callLog, note, additionalSubmission, aiNote, transcript, recordingLink, composedLogDetails, ... })` — required**
Create the CRM activity/note/time-entry for the call. Returns
`{ logId, returnMessage?, extraDataTracking? }`. Use `additionalSubmission` to read any
custom manifest fields the user filled in (e.g. which matter/deal to link — see
appconnect-contact-matching for where those options come from).

**`updateCallLog({ user, thirdPartyLogId, existingCallLog, callLog, recordingLink, ... })` — required**
Update the previously-created log with new data (recording link, finalized AI notes,
user-edited fields). Read `existingCallLog`/`existingCallLogDetails` and only overwrite
the fields this connector owns — don't stomp on manual edits the CRM user made directly
in the CRM.

**`getCallLog({ user, thirdPartyLogId, authHeader, ... })` — recommended**
Fetch the current state of a previously-created log so `updateCallLog` can merge rather
than overwrite.

**`getLogFormatType()` — recommended**
Declare how this connector wants the log body composed (plain text, HTML, or Markdown),
letting core assemble a consistent body (call details, agent notes, AI summary) instead
of the connector hand-building strings.

**`upsertCallDisposition({ user, authHeader, callLog, dispositions, ... })` — optional,
sub-feature of call logging**
A "disposition" is a call outcome/category (e.g. "Interested," "No answer," "Follow
up," "Do not call") that some CRMs track as its own distinct record on the contact or
deal, separate from the log entry/activity itself. This interface creates or updates
that disposition record. Not every CRM has this concept — only implement it if the
target CRM's API exposes a disposition/outcome field or object; otherwise skip it and
rely on `createCallLog`/`updateCallLog` alone to capture the call.

## Reference patterns

- `src/connectors/pipedrive`: creates a CRM activity via REST, with account-level
  caching of available activity types (lazy 24h TTL refresh) and a
  `resolveActivityType()` helper worth modeling if the target CRM has a similar
  configurable-type concept.
- `src/connectors/clio`: creates both a time entry and an activity log, reads
  `additionalSubmission.matters` to link the call, and gates behavior on user settings
  (e.g. whether time tracking is enabled) — a good example of settings-driven logging
  behavior (settings themselves are owned by appconnect-settings-admin).

## Notes

- Don't invent the exact request/response shape from memory — confirm current field
  names against `docs/developers/interfaces/createCallLog.md`,
  `updateCallLog.md`, `getCallLog.md`, and `getLogFormatType.md` before implementing, and
  cross-check `upsertCallDisposition.md` if disposition tracking is in scope.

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
