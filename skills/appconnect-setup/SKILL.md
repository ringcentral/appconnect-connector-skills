---
name: appconnect-setup
description: >
  Scaffolds a new, standalone App Connect code-connector project using the
  `@app-connect/cli` template: derives the project name from the target CRM, handles
  directory/name collisions, initializes git and a GitHub repo, installs dependencies,
  and prepares the local `.env`. Use when the user is starting a brand-new App Connect
  connector and needs the initial project structure in place, or says things like "set
  up the project for my new connector", "scaffold the Foo connector", "get my dev
  environment ready for App Connect". Usually invoked by appconnect-build-connector as
  the first step of a build, but can run standalone if the user just wants the skeleton.
---

# App Connect Setup

Get a new connector from zero to "runs locally and can be pointed at from a Developer
Console profile." Don't implement any real interface logic here — that's the job of the
auth/contact-matching/call-logging/etc. skills. This skill produces the scaffold only.

## Scope

This skill only builds **standalone, code connectors**:

- **Standalone**: its own project/repo created from the `@app-connect/cli` template —
  never a connector bundled inside a checkout of `rc-unified-crm-extension` itself. Per
  this project's own rules, the `rc-unified-crm-extension` source is never edited.
- **Code connector**: a real Node.js/Express server implementing the connector
  interfaces in TypeScript — not a **proxy connector** (a pure `proxyConfig` JSON
  definition with no server, configured entirely in the Developer Console).

**Disclaimer:** this skill (and the auth/contact-matching/call-logging skills it hands
off to) does not currently support proxy connectors. If the user wants a proxy
connector — likely a good fit if the target CRM has simple, predictable REST endpoints
and no need for custom retry/token-refresh/multi-call logic — point them at
`docs/developers/proxy-connector.md` in the App Connect repo instead of running this
skill.

## Step 1: Get the CRM name

Ask only for the target CRM/platform name (e.g. "Zendesk"). Derive from it:

- **Connector key**: camelCase, e.g. `zendesk` — used in code and manifest.
- **Project/directory name**: `appconnect-<crm>-connector` (kebab-case), e.g.
  `appconnect-zendesk-connector`.

Don't ask for a bundled-vs-standalone choice — this skill is standalone-only (see
Scope above).

## Step 2: Handle name/directory collisions

Before scaffolding, check whether `appconnect-<crm>-connector` already exists in the
current working directory's parent (or wherever new projects get created).

If it exists:

1. Inspect the existing directory (package.json name/description, README, git remote,
   `src/connectors/*` contents) to figure out whether it's a prior/parallel attempt at
   this same connector, or something unrelated that happens to collide.
2. Tell the user what you found, then ask them to choose:
   - **Overwrite and start over** — only if they confirm the existing directory is
     abandoned/stale work they're fine losing.
   - **Use an alternative unique name** — suggest the pattern
     `appconnect-<crm>-connector-2` (incrementing further if that's also taken).

Don't guess silently in either direction — a wrong guess here means scaffolding on top
of (or discarding) someone else's work.

## Step 3: Scaffold from the template

**Preflight network check — do this first, before running `npx`.** `@app-connect/cli
init` downloads its template from GitHub (`github.com/.../archive/*.tar.gz`, which
redirects to `codeload.github.com`), not from npm. Sandboxed environments (including
Claude's Cowork sandbox) often allowlist `registry.npmjs.org` but block
`codeload.github.com`, `raw.githubusercontent.com`, and `api.github.com` — and that
failure otherwise only surfaces after `npx` has already resolved, installed, and started
the CLI, which burns real time and tokens before failing. Check reachability cheaply
first:

```bash
curl -sI --max-time 5 https://codeload.github.com -o /dev/null -w '%{http_code}\n'
```

- Any HTTP status code (even a 4xx) means the host is reachable — proceed with the
  scaffold command below.
- A curl error (timeout, connection refused, DNS failure, exit code non-zero with no
  status line) means the archive download will fail the same way. Don't retry, and don't
  try to route around it (mirrors, raw IPs, alternate hosts, `--registry` tricks) — in
  this environment it's a deliberate network policy, not a transient glitch.

If blocked, stop immediately and tell the user directly: scaffolding needs to reach
GitHub's archive endpoints, which this sandbox doesn't allow. Then ask how they'd like to
proceed — don't ask this before probing, since whether there's a real decision to make
depends on the probe result:

- **Guide me** — print the exact commands below for the user to run themselves, in any
  environment with unrestricted network (their own machine, a CI runner, etc.), then pick
  back up at Step 4 once they confirm the project directory exists.
- **Hand me the archive** — if the user has another way to get the template tarball into
  the workspace folder (an internal mirror, VPN access, a teammate's existing clone),
  unpack/proceed from there instead.

```bash
npx @app-connect/cli init <project-name>
cd <project-name>
npm install
```

Default to **npm** as the package manager unless the user says otherwise.

Verify the generated project's Node.js version requirement against the live
`getting-started.md` prerequisites rather than assuming a fixed version — check it with
`node -v` and flag a mismatch instead of hardcoding an expected version in this skill.

## Step 4: Local dev hygiene

- Confirm/add a `.gitignore` covering `node_modules/`, `.env`, build output (e.g.
  `dist/`), and `.DS_Store` — the template should already ignore most of these, but
  verify rather than assume.
- Create `.env` from the template's `.env.test` (`cp .env.test .env`, or
  `Copy-Item .env.test .env` on Windows). Leave the actual values for the auth skill to
  fill in — this step just makes sure the file exists and is already git-ignored. This
  local `.env` is distinct from the deployed-secrets configuration described in
  `docs/developers/deploy.md` (that covers env vars for the App Connect *server*
  deployment, not a connector project's local dev secrets) — don't conflate the two.
- Write a short starter README (project name, one-line description, how to run
  `npm run dev`) if the template doesn't already include one worth keeping.
- Initialize git if not already initialized by the CLI, and make an initial commit.
- If the user has a GitHub repo URL for this project, add it as the `origin` remote
  (don't push automatically — confirm with the user first).

## Step 5: Hand off

Report what was created (directory, files, initial commit) and confirm the connector
key before the auth skill runs — that decision is load-bearing for everything
downstream. Remind the user that a Developer Console connector profile (CRM name, auth
type, server URL) still needs to be created manually, and that OAuth-based connectors
will additionally need an HTTPS tunnel (ngrok or similar, per
`docs/developers/getting-started.md`) for local testing since redirect URIs generally
can't point at plain `localhost`.

## Notes

- Don't guess at exact CLI commands, package names, or manifest field names if the docs
  are available to check — this skill's job is scaffolding correctness, and a wrong
  scaffold compounds into every later step.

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
appconnect-build-connector), skip this section entirely — but if you're the one that
just scaffolded the project (this is appconnect-setup) and the orchestrator handed you
a confirmed plan, that plan is what seeds `PROGRESS.md` in the first place — see
appconnect-build-connector's own Step 3.
