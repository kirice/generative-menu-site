# Generative Menu — live development status

**Last checked:** 14 December 2026  
**Release state:** two separate public Vercel deployments are live. The restaurant app now loads its own editor entry point; the editor is still a local-only prototype, with no backend, accounts or cloud sync.

This is the public, safe-to-share progress board. Application source, private development history, secrets and restaurant data stay out of this repository.

## Live products

- **[Marketing website](https://generative-menu.vercel.app/)** — public product presentation, capabilities, pilot information and demo entry.
- **[Restaurant application](https://generative-menu-app.vercel.app/)** — separate installable PWA entry for the restaurant workspace.
- **[Guest menu demo](https://generative-menu.vercel.app/demo)** — Casa Lume sample menu, also available from the application at [app /demo](https://generative-menu-app.vercel.app/demo).
- **[Restaurant editor](https://generative-menu-app.vercel.app/studio)** — local demo workspace. Changes are saved only in the current browser/device.

Both Vercel projects are linked to the private source repository and receive deployments from pushes to `main`. The source repository remains private.

## Architecture

The three interfaces are deliberately separate:

1. **Marketing site** — product explanation, demo, pilot and future purchase/onboarding.
2. **Restaurant app** — the standalone PWA where a restaurant team will manage its workspace and menu.
3. **Guest menu** — public restaurant-facing view, eventually served from a published restaurant snapshot/slug.

The marketing site no longer embeds the restaurant editor. Its restaurant entry points open the separate application. The app can navigate back to the marketing site. Vercel SPA rewrites serve direct links such as `/demo` and `/studio`.

## What is currently implemented

| Area | State | Notes |
|---|---|---|
| Marketing site | Live | Russian product explanation, feature overview, pilot positioning and links |
| Standalone restaurant app | Live | Separate Vercel project, own app entry point and PWA manifest identity |
| Guest menu | Live demo | Casa Lume sample, search, categories, item details and availability |
| Restaurant Studio editor | Local demo | Add/edit/delete, availability, themes, duplicate, reorder, JSON backup/restore |
| Adaptive layout | Implemented, deterministic | Content-aware compact / standard / wide / featured composition; not LLM-generated |
| Local persistence | Implemented | Browser-local menu snapshot and validation |
| PWA shell | Implemented | Initial online visit required; app shell and previously loaded assets can be cached |
| Direct route fallback | Implemented | Vercel rewrites app routes to the SPA entry point |
| Automated checks | Passing through CI #151 | 60 tests passed, 0 failed; TypeScript and production build pass |
| Accounts / cloud sync | Not implemented | No backend provisioned |
| Restaurant tenant isolation | Not implemented | SQL remains a review-only draft |
| Publishing / per-restaurant QR | Not implemented | Current guest view is demo data |
| LLM-generated design | Not implemented | Current layout engine is deterministic |
| Billing | Not implemented | No payment integration |

## Verified deployments

- Marketing Vercel project: `generative-menu`, project ID `prj_CAoBfgvtTifgEIm5xDRAmgPYa9Pr`.
- Restaurant app Vercel project: `generative-menu-app`, project ID `prj_vofLLtaY1vEPTlXykq0ujIUUhvDi`.
- Both production deployments were verified READY on commit `b7648c248c4396812426cd245164870adf2eeb17`.
- Direct HTTP checks returned 200 for the marketing root, app root, app `/studio`, app `/demo`, and marketing `/demo`.
- CI #151 passed for commit `b7648c248c4396812426cd245164870adf2eeb17`: [run #151](https://github.com/kirice/generative-menu/actions/runs/49222279749). It reports 60 tests passed and 0 failed.

## Current product limitations

- The editor stores data only in the current browser/device. The marketing site and app do not yet share cloud data.
- No real authentication, restaurant tenant membership, cloud sync, cloud image storage, publishing/rollback, cross-device collaboration, payments or billing.
- No actual LLM-based layout generation yet; the current layout engine uses deterministic rules.
- No completed real-device visual QA pass yet. The initial mobile screenshot exposed a layout issue; thumbnail containment was fixed and shared responsive/header CSS is now loaded by the app. Further Android/iOS interaction testing is still needed.
- The demo restaurant and its menu data are illustrative, not connected to a real restaurant.

## Source and CI

- [Private source repository](https://github.com/kirice/generative-menu) — source code and full change history (requires repository access).
- [Latest CI run #151](https://github.com/kirice/generative-menu/actions/runs/49222279749) — 60 tests passed, 0 failed; TypeScript and production build passed.
- [Latest source commit](https://github.com/kirice/generative-menu/commit/b7648c248c4396812426cd245164870adf2eeb17) — handoff documentation for the verified split deployments.
- [All CI runs](https://github.com/kirice/generative-menu/actions) — every push runs automated checks.

No paid service was activated. Existing Supabase projects were not changed. The new backend is still blocked by the free-tier active-project limit, so no production restaurant data is being written anywhere.

## Release rule

A feature is called live only after a public HTTPS URL is checked. A feature is called cloud-backed only after multi-tenant access tests pass. A feature is called AI-generated only after an actual model integration and strict output validation exist.
