---
name: app-connect-setup
description: >
  Scaffolds a new RingCentral App Connect connector project: installs dependencies,
  creates the connector directory/entry file, registers a skeleton entry in
  manifest.json, and prepares local dev (env file, HTTPS tunnel for OAuth testing).
  Use when the user is starting a brand-new App Connect connector and needs the initial
  project structure in place, or says things like "set up the project for my new
  connector", "scaffold the Foo connector", "get my dev environment ready for App
  Connect". Usually invoked by app-connect-build-connector as the first step of a build,
  but can run standalone if the user just wants the skeleton.
---

# App Connect Setup

Get a new connector from zero to "runs locally and can be pointed at from a Developer
Console profile." Don't implement any real interface logic here — that's the job of the
auth/contact-matching/call-logging/etc. skills. This skill produces stubs.

## Step 1: Gather basics

- Connector key (kebab/camelCase identifier used in code and manifest, e.g. `zendesk`)
- Display name shown to users (e.g. "Zendesk")
- Is this connector being added inside a checkout of `rc-unified-crm-extension`
  (bundled connector), or as a standalone project using the App Connect CLI/template?
  Ask if it's not obvious from the current working directory.

## Step 2: Scaffold

**If working inside the extension repo** (bundled connector):
- Create `src/connectors/<name>/index.ts` with stub exports for the required interfaces
  (`getAuthType`, `getUserInfo`, `findContact`, `createCallLog`, `updateCallLog`, plus
  whichever auth function the chosen auth type needs) that return clearly-marked
  "not implemented" responses — the later skills fill these in for real.
- Add a corresponding entry under `platforms` in `src/connectors/manifest.json` with the
  minimum required fields (`name`, `displayName`, `auth.type`, `environment.type`).
  Confirm the exact current manifest schema against `docs/developers/manifest.md` in
  that repo before writing it — the schema can gain fields over time.

**If standalone**: check whether the App Connect CLI/template referenced in
`docs/developers/getting-started.md` is still the recommended path (verify against the
live doc rather than assuming — CLIs change), and follow it. At minimum this means
Node.js installed, dependencies installed, an Express-style entry point, and a
`src/connectors/<name>.ts`-equivalent file with the same stub exports as above.

## Step 3: Local dev environment

- Copy the repo's `.env.test` (or equivalent) to `.env` and note which variables the
  chosen auth type will need — the auth skill fills in the actual values, this step just
  makes sure the file exists so the auth skill isn't also doing setup work.
- If the auth type is OAuth, flag that local testing needs an HTTPS tunnel (ngrok or
  similar) since OAuth redirect URIs generally can't point at plain `localhost`. Don't
  set the tunnel up automatically (it requires an interactive login/account) — just tell
  the user it's needed and point them at whichever tool the repo's docs recommend.
- Confirm whether a Developer Console profile (CRM URL, auth type, server URL) needs to
  be created for this connector to be testable end-to-end, and remind the user this is a
  manual step outside the codebase.

## Step 4: Hand off

Report what was created (files + manifest entry), and confirm the connector key and
auth type before the auth skill runs — those two decisions are load-bearing for
everything downstream.

## Notes

- Don't guess at exact CLI commands, package names, or manifest field names if the docs
  are available to check — this skill's job is scaffolding correctness, and a wrong
  scaffold compounds into every later step.
