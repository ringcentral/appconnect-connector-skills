---
name: app-connect-sms-logging
description: >
  Implements SMS/message logging for an App Connect connector — createMessageLog and
  updateMessageLog. Use when the user needs text messages (or fax/voicemail) written to
  the CRM as notes/activities, grouped by conversation, e.g. "add SMS logging to my
  connector", "log text messages to the CRM", "group texts by conversation like the call
  logging does". Optional — only run this as part of a full build via
  app-connect-build-connector if the user selected SMS logging in scope.
---

# App Connect SMS/Message Logging

Optional but common. Messages are grouped by conversation and day rather than logged
one-by-one, which changes the create-vs-update decision compared to call logging.

## The flow

The first message in a new conversation/day group calls `createMessageLog`. Subsequent
messages in that same group call `updateMessageLog` to append to the existing log
instead of creating a new one each time. Shared/team SMS uses a `conversationLogId` to
decide whether to create or update. See `docs/developers/logging-sms.md` in the App
Connect repo for the exact grouping rules.

## Interfaces

**`createMessageLog({ user, contactInfo, authHeader, message, additionalSubmission, ... })`**
Create the CRM note/activity for the first message in a group. Custom fields declared
under the manifest's `page.messageLog.additionalFields[]` arrive as
`additionalSubmission`, same pattern as call logging.

**`updateMessageLog({ user, contactInfo, authHeader, thirdPartyLogId, message, ... })`**
Append a new message to an existing log for the same conversation/day group.

## Notes

- Contact-dependent custom fields (e.g. linking a text thread to a deal) use the same
  `additionalInfo` / manifest `const` pattern as call logging — see
  app-connect-contact-matching for where those options originate.
- Confirm exact field names against `docs/developers/interfaces/createMessageLog.md` and
  `updateMessageLog.md` before implementing.
- If the target CRM has a natural "conversation" or "thread" concept, prefer mapping
  onto that rather than creating a flat list of individual message notes — it keeps the
  CRM record readable.
