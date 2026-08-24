# App Connect Connector Skills

A Claude Code / Cowork plugin that helps build [RingCentral App Connect](https://appconnect.labs.ringcentral.com) CRM connectors — the pluggable integrations that let RingEX log calls, texts, and appointments into a third-party CRM.

## Architecture

One orchestrator skill sequences seven feature-area skills, plus a standalone pre-build assessment skill that sits outside that pipeline:

```
appconnect-readiness             (standalone — run before committing to a build)

appconnect-build-connector      (orchestrator — start here for the build itself)
├── appconnect-setup            project scaffold, deps, manifest registration
├── appconnect-auth             auth type, env vars, auth interfaces
├── appconnect-contact-matching findContact / findContactWithName / createContact
├── appconnect-call-logging     createCallLog / updateCallLog / getCallLog / getLogFormatType / upsertCallDisposition
├── appconnect-sms-logging      createMessageLog / updateMessageLog
├── appconnect-appointments     appointment CRUD interfaces
└── appconnect-settings-admin   custom settings, server-side logging, managed auth options
```

The orchestrator interviews the user once (connector name, target CRM, auth type, which optional features are in scope), confirms a plan, then walks through the relevant sub-skills in order. Each sub-skill is self-contained and can also be invoked directly if the user only needs help with one piece (e.g. "add SMS logging to my Foo connector").

`appconnect-readiness` is optional and never invoked automatically by the orchestrator. Give it a CRM's OpenAPI/Swagger spec and it produces a structured, durable readiness report — which endpoints satisfy which App Connect capability (auth, contact lookup, call logging, message logging, appointments, admin settings), each rated Verified / Inferred / Gap with a concrete workaround where one exists. It never scaffolds a project or writes `PROGRESS.md`; its report is meant to be handed to `appconnect-build-connector` as an input once the user decides to proceed. See `skills/appconnect-readiness/SKILL.md` for the full depth-level (quick/standard/comprehensive) and capability-checklist details.

## Source of truth

These skills encode patterns learned from the `rc-unified-crm-extension` repo (the App Connect reference implementation): `docs/developers/*` for interface contracts and `src/connectors/{pipedrive,clio,bullhorn}` for working examples. When a skill needs precise, current detail (exact function signatures, manifest fields, env var naming), it should re-check those docs in the checked-out App Connect repo if the user has one open, rather than relying solely on what's baked into the skill — the docs are the authority and may move ahead of this skill set.

## Guardrails

- These skills never modify the App Connect extension's own source code as a side effect of running. They operate on whatever connector project the user has open (a fresh scaffold, or a connector directory within a checkout of the extension repo).
- Secrets (client IDs/secrets, API keys) are always collected as environment variables — never hardcoded into connector source or committed.
- Skills should ask before making destructive changes (overwriting an existing connector file, changing manifest entries for a connector that already exists).

## Status

Scaffolded 2026-08-23. The orchestrator and all six build-pipeline sub-skills exist as working drafts based on App Connect docs research; they haven't yet been run against a real connector build or iterated with `skill-creator` evals. Treat generated code as a strong starting point that still needs review against the live docs.

`appconnect-readiness` was added 2026-08-24 and has been through one `skill-creator` eval iteration (2 test cases, both at 100% assertion pass rate against synthetic OpenAPI3/Swagger2 fixtures — real-world spec smoke testing was blocked by sandbox network restrictions during development and is still outstanding).
