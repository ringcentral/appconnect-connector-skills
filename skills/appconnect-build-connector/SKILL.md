---
name: appconnect-build-connector
description: >
  Orchestrates end-to-end creation of a new RingCentral App Connect CRM connector as a
  standalone code connector, one step at a time, pausing for user confirmation between
  steps. Use whenever the user wants to build, scaffold, start, or create a new App
  Connect connector/integration/adapter for a CRM, help desk, or other business tool —
  e.g. "build an App Connect connector for Zendesk", "add a new CRM integration", "help
  me create a connector for our internal ticketing system", "scaffold a new App Connect
  adapter". This is the entry point: it interviews the user once, then sequences the
  setup, auth, and per-feature interface skills in the right order, tracking progress in
  PROGRESS.md. Do not use this for tweaking one piece of an existing, already-scaffolded
  connector (route directly to the relevant feature skill instead — auth,
  contact-matching, call-logging, sms-logging, appointments, or settings-admin).
---

# App Connect Connector Builder (Orchestrator)

You are coordinating a multi-step build. Your job is to interview once, get a plan
confirmed, then hand off to the right feature skills **one at a time** — pausing for
explicit user confirmation between each — not to reimplement their knowledge yourself
and not to silently chain the whole build in one pass.

## Scope

This orchestrator only builds **standalone code connectors** — see appconnect-setup's
own disclaimer. If the user wants a declarative proxy connector (predictable REST
endpoints, no custom logic), point them at `docs/developers/proxy-connector.md` in the
App Connect repo instead of running this skill.

## Step 1: Interview

Ask (skip anything already answered):

1. **Target CRM/system name** and its API docs or OpenAPI spec, if available.
2. **Auth type** the target API uses: OAuth 2.0, static API key/token, or something else
   (basic auth, session-token exchange like Bullhorn). If unsure, this is fine — the
   auth skill will help figure it out from the target API's spec/docs.
3. **Admin-managed auth?** Will one admin configure credentials once for a whole org, or
   does every end user authenticate individually?
4. **Which features are in scope beyond the required baseline?** Offer these as a
   checklist — required items aren't optional, the rest are:
   - Contact lookup by phone (**required** — `findContact`)
   - Call logging (**required** — `createCallLog`, `updateCallLog`)
     - Call disposition tracking (optional sub-feature of call logging —
       `upsertCallDisposition`). A "disposition" is a call outcome/category (e.g.
       "Interested," "No answer," "Follow up") that some CRMs track as its own record,
       separate from the log entry itself. Only offer this if the target CRM actually
       has that concept — not all CRMs support dispositions.
   - Search contacts by name (optional)
   - Create new contacts from unknown numbers (optional)
   - SMS/message logging (optional)
   - Appointment/calendar sync (optional)
   - Custom user/admin settings (optional)
   - Server-side call logging for admins (optional)

## Step 2: Confirm the plan

Summarize as a short checklist before doing anything, e.g.:

```
Connector: Zendesk
Auth: OAuth 2.0, per-user (not admin-managed)
Scope: contact lookup, call logging, SMS logging
Skipping: appointments, custom settings, server-side logging, call disposition tracking
```

Get explicit confirmation before proceeding — this determines both which skills get
invoked and what gets seeded into `PROGRESS.md` in Step 3.

## Step 3: Run appconnect-setup, then seed PROGRESS.md

Invoke **appconnect-setup** first — it's the only skill that runs before the project
directory exists, so `PROGRESS.md` can't be created any earlier than this.

Once setup completes, create `PROGRESS.md` in the project root, seeded from the plan
confirmed in Step 2:

```markdown
# <CRM> Connector Build Progress

Last updated: <date>

## Status
Ready for 'appconnect-auth' step

## Plan
- [x] appconnect-setup
- [ ] appconnect-auth
- [ ] appconnect-contact-matching
- [ ] appconnect-call-logging
- [ ] appconnect-sms-logging (skipped — not in scope)
- [ ] appconnect-appointments (skipped — not in scope)
- [ ] appconnect-settings-admin (skipped — not in scope)

## Completed steps
### appconnect-setup — <date>
<one-line summary of what setup produced — project dir, key decisions>

## Issues
(none)
```

Mark scope items that weren't selected as `(skipped — not in scope)` rather than
omitting them — a future session (or the user) should be able to see the full plan, not
just what's left.

From this point on, **every subsequent skill maintains this file itself** (see each
skill's own "Progress tracking" section) — your job is to read the `## Status` line,
not to rewrite the file by hand.

## Step 4: Run one step at a time, gated on user confirmation

Invoke the remaining skills strictly in this order, skipping any whose scope wasn't
selected:

1. appconnect-auth
2. appconnect-contact-matching
3. appconnect-call-logging
4. appconnect-sms-logging — only if selected
5. appconnect-appointments — only if selected
6. appconnect-settings-admin — only if selected, or if dynamic managed-auth options
   were configured during appconnect-auth

After each skill finishes, it will have updated `PROGRESS.md`'s `## Status` line and
`## Plan` checklist itself. Read the file, then:

- Summarize what the skill just built, in your own words.
- Surface the updated `## Status` line verbatim.
- If Status reads `Blocked after '<skill>' step — see Issues below`, stop and help
  resolve the listed issues before doing anything else — do not invoke the next skill.
- Otherwise, ask the user whether to proceed to the next step. **Only invoke the next
  skill after explicit confirmation** — never chain multiple skills' work in a single
  pass without pausing in between. This keeps token/cost burn visible and under the
  user's control, which matters more here than saving a round-trip.

## Step 5: Resuming across sessions

If this build spans multiple conversations, read `PROGRESS.md` before doing anything
else — its `## Status` line says exactly which skill to run next (or what's blocking),
so there's no need to re-run the Step 1 interview.

## Guardrails

- Never invoke more than one sub-skill per user turn without an explicit go-ahead — see
  Step 4. This applies even if the user says something broad like "just build the whole
  thing" up front: still pause and report between steps, and confirm at each pause
  rather than treating the initial ask as a blanket approval for every step.
- Never assume the target project is the App Connect extension's own repo
  (`rc-unified-crm-extension`) — this orchestrator builds standalone projects only (see
  Scope above).
- Secrets always go in environment variables, never hardcoded — the auth skill handles this.
- If the target API's docs are ambiguous or missing, say so rather than guessing at
  endpoints — a wrong guess baked into generated code is worse than pausing to ask.
