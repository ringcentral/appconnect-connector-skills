# App Connect Connector Skills

A Claude Code / Cowork plugin that helps build [RingCentral App Connect](https://appconnect.labs.ringcentral.com) CRM connectors — the pluggable integrations that let RingEX log calls, texts, and appointments into a third-party CRM.

## Architecture

One orchestrator skill sequences seven feature-area skills:

```
app-connect-build-connector      (orchestrator — start here)
├── app-connect-setup            project scaffold, deps, manifest registration
├── app-connect-auth             auth type, env vars, auth interfaces
├── app-connect-contact-matching findContact / findContactWithName / createContact
├── app-connect-call-logging     createCallLog / updateCallLog / getCallLog / getLogFormatType / upsertCallDisposition
├── app-connect-sms-logging      createMessageLog / updateMessageLog
├── app-connect-appointments     appointment CRUD interfaces
└── app-connect-settings-admin   custom settings, server-side logging, managed auth options
```

The orchestrator interviews the user once (connector name, target CRM, auth type, which optional features are in scope), confirms a plan, then walks through the relevant sub-skills in order. Each sub-skill is self-contained and can also be invoked directly if the user only needs help with one piece (e.g. "add SMS logging to my Foo connector").

## Source of truth

These skills encode patterns learned from the `rc-unified-crm-extension` repo (the App Connect reference implementation): `docs/developers/*` for interface contracts and `src/connectors/{pipedrive,clio,bullhorn}` for working examples. When a skill needs precise, current detail (exact function signatures, manifest fields, env var naming), it should re-check those docs in the checked-out App Connect repo if the user has one open, rather than relying solely on what's baked into the skill — the docs are the authority and may move ahead of this skill set.

## Guardrails

- These skills never modify the App Connect extension's own source code as a side effect of running. They operate on whatever connector project the user has open (a fresh scaffold, or a connector directory within a checkout of the extension repo).
- Secrets (client IDs/secrets, API keys) are always collected as environment variables — never hardcoded into connector source or committed.
- Skills should ask before making destructive changes (overwriting an existing connector file, changing manifest entries for a connector that already exists).

## Status

Scaffolded 2026-08-23. The orchestrator and all six sub-skills exist as working drafts based on App Connect docs research; they haven't yet been run against a real connector build or iterated with `skill-creator` evals. Treat generated code as a strong starting point that still needs review against the live docs.
