# Generative Menu — live development status

**Last checked:** 14 December 2026  
**Release state:** prototype build passes CI; **not deployed as a public app**.

This is the public, safe-to-share progress board. Application source, private development history, secrets and restaurant data stay out of this repository.

## Where to look

- [Private source repository](https://github.com/kirice/generative-menu) — source code and full change history (requires repository access).
- [Latest quality-gates run](https://github.com/kirice/generative-menu/actions/runs/49165115944) — run #129, successful.
- [Latest verified source commit](https://github.com/kirice/generative-menu/commit/673bae3177c9b64d58b3215fca0eb350ae09a928) — latest `main` commit (documentation-only follow-up; latest build is from CI #129).
- [All CI runs](https://github.com/kirice/generative-menu/actions) — every push runs automated checks.

## What is currently implemented

| Area | State | Notes |
|---|---|---|
| Product landing page | Implemented in build | Russian product explanation and pilot positioning |
| Guest menu | Implemented in build | Casa Lume demo, search, categories, item details, availability |
| Local Studio editor | Implemented in build | Add/edit/delete, availability, themes, duplicate and reorder |
| Adaptive layout | Implemented, deterministic | Content-aware compact / standard / wide / featured card composition; not LLM-generated |
| Local persistence | Implemented | Browser-local menu snapshot and validation |
| Backup / restore | Implemented | Versioned JSON export/import with validation and confirmation |
| PWA shell | Implemented | First successful online load required; previously loaded shell/content can be cached |
| Automated checks | Passing | 56 tests passed, 0 failed in run #129; TypeScript and production build pass |
| Accounts / cloud sync | Not implemented | No backend provisioned |
| Restaurant workspaces / tenant isolation | Not implemented | SQL is a review-only draft |
| Publish / QR per restaurant | Not implemented | Demo route only |
| LLM-generated design | Not implemented | Current layout engine is deterministic |
| Billing | Not implemented | No payment integration |

## What the current build looks like

There are three product surfaces in the compiled application:

1. / — the Russian product landing page.
2. /demo — a guest-facing sample menu for the fictional restaurant Casa Lume.
3. /studio — a local demonstration editor for that sample menu.

The editor changes are stored only in the browser/device at this stage. They do not sync to another phone or restaurant account.

## How to inspect the actual build

The latest successful workflow uploads a build artifact named generative-menu-site. Open the [latest successful Actions run](https://github.com/kirice/generative-menu/actions/runs/49165115944), scroll to **Artifacts**, and download `generative-menu-site` (artifact ID `16697202482`, 112,711 bytes). Unzip it and open index.html through a local static server. The source repo is private; the artifact contains compiled static output, not the source tree.

## Deployment

The public repository is a deployment target only. It currently does not contain the compiled application and no public app URL is advertised. The build artifact was verified, but publishing it and enabling a hosting target remain separate steps.

No paid service has been activated. Existing Supabase projects were not changed. The new backend is blocked by the free-tier active-project limit, so no production data is being written anywhere.

## Release rule

A feature is called live only after a public HTTPS URL is checked. A feature is called cloud-backed only after multi-tenant access tests pass. A feature is called AI-generated only after an actual model integration and strict output validation exist.
