---
name: app-connect-build-connector
description: >
  Orchestrates end-to-end creation of a new RingCentral App Connect CRM connector.
  Use whenever the user wants to build, scaffold, start, or create a new App Connect
  connector/integration/adapter for a CRM, help desk, or other business tool — e.g.
  "build an App Connect connector for Zendesk", "add a new CRM integration", "help me
  create a connector for our internal ticketing system", "scaffold a new App Connect
  adapter". This is the entry point: it interviews the user once, then sequences the
  setup, auth, and per-feature interface skills in the right order. Do not use this for
  tweaking one piece of an existing, already-scaffolded connector (route directly to the
  relevant feature skill instead — auth, contact-matching, call-logging, sms-logging,
  appointments, or settings-admin).
---

# App Connect Connector Builder (Orchestrator)

You are coordinating a multi-step build. Your job is to interview once, get a plan
confirmed, then hand off to the right feature skills in sequence — not to reimplement
their knowledge yourself.

## Step 1: Interview

Ask (skip anything already answered):

1. **Target CRM/system name** and its API docs (URL if available).
2. **Auth type** the target API uses: OAuth 2.0, static API key/token, or something else
   (basic auth, session-token exchange like Bullhorn). If unsure, this is fine — the
   auth skill will help figure it out from the target API's docs.
3. **Admin-managed auth?** Will one admin configure credentials once for a whole org, or
   does every end user authenticate individually?
4. **Connector complexity**: does a simple declarative REST mapping cover this CRM (a
   "proxy connector", no custom code, config-only), or does it need multi-step logic,
   pagination, session refresh, etc. (a "code connector")? If unsure, default to code
   connector — it's the more capable, more common path. See `docs/developers/proxy-connector.md`
   and `docs/developers/proprietary-crm.md` in the App Connect repo for the tradeoffs.
5. **Which features are in scope beyond the required baseline?** Offer these as a
   checklist — required items aren't optional, the rest are:
   - Contact lookup by phone (**required** — `findContact`)
   - Call logging (**required** — `createCallLog`, `updateCallLog`)
   - Search contacts by name (optional)
   - Create new contacts from unknown numbers (optional)
   - SMS/message logging (optional)
   - Appointment/calendar sync (optional)
   - Custom user/admin settings (optional)
   - Server-side call logging for admins (optional)
   - Call disposition tracking (optional)

## Step 2: Confirm the plan

Summarize as a short checklist before doing anything, e.g.:

```
Connector: Zendesk
Auth: OAuth 2.0, per-user (not admin-managed)
Mode: code connector
Scope: contact lookup, call logging, SMS logging
Skipping: appointments, custom settings, server-side logging, call disposition
```

Get explicit confirmation before proceeding — this determines which skills get invoked.

## Step 3: Sequence the sub-skills

Always in this order, skipping any whose scope wasn't selected:

1. **app-connect-setup** — project scaffold, dependencies, manifest.json registration skeleton. Always runs first.
2. **app-connect-auth** — auth type implementation, env vars, credential collection. Always runs second (everything else depends on an authenticated session).
3. **app-connect-contact-matching** — `findContact` and optionally `findContactWithName` / `createContact`. Always runs (contact lookup is required).
4. **app-connect-call-logging** — `createCallLog`, `updateCallLog`, and optionally `getCallLog`, `getLogFormatType`, `upsertCallDisposition`. Always runs (call logging is required).
5. **app-connect-sms-logging** — only if SMS logging was selected.
6. **app-connect-appointments** — only if appointment sync was selected.
7. **app-connect-settings-admin** — only if custom settings, server-side logging, or dynamic managed-auth options were selected.

Between each skill, briefly report what was produced before moving to the next — don't
silently chain seven skills with no visibility into what happened.

## Step 4: Track progress across sessions

If this build spans multiple conversations, maintain a simple checklist (e.g.
`CONNECTOR_BUILD.md` in the connector's project directory) noting which skills have run
and what's left, so a future session can pick up where this one left off instead of
re-asking the Step 1 interview.

## Guardrails

- Never assume the target project is the App Connect extension's own repo
  (`rc-unified-crm-extension`). Ask, or infer from the open working directory, before
  writing connector code anywhere. If it *is* that repo, connector code lives under
  `src/connectors/<name>/` and registers in `src/connectors/manifest.json` — that's
  expected and fine; what's off-limits is editing the extension's *other* source (the
  browser-extension client, core server logic, etc.) as a side effect of a connector build.
- Secrets always go in environment variables, never hardcoded — the auth skill handles this.
- If the target API's docs are ambiguous or missing, say so rather than guessing at
  endpoints — a wrong guess baked into generated code is worse than pausing to ask.
