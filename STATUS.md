# Generative Menu — live development status

**Last checked:** 14 December 2026  
**Current priority:** finish the normal restaurant application first. The marketing site is only a presentation surface; the Casa Lume demo is secondary.

## Live products

- **[Marketing website](https://generative-menu.vercel.app/)** — product information and a separate fictional demo.
- **[Restaurant application](https://generative-menu-app.vercel.app/)** — standalone installable PWA and the primary product.
- **[Restaurant workspace](https://generative-menu-app.vercel.app/studio)** — first-run setup, then the restaurant's own workspace.
- **[Restaurant menu preview](https://generative-menu-app.vercel.app/menu)** — preview of the restaurant's own profile and menu on the current device.
- **[Casa Lume demo](https://generative-menu-app.vercel.app/demo)** — isolated sample only; not used as the default restaurant.

## Architecture

1. **Marketing site** explains the product and can show a demo. It is not the restaurant workspace.
2. **Restaurant app** is the actual product, deployed separately as a PWA.
3. **Guest menu** is a separate view of restaurant-owned data. The `/menu` route currently previews local workspace data; public `/r/:slug` publishing is not yet implemented.

## Normal restaurant app — implemented

- First-run setup asks for restaurant name, short description, city and a reserved menu slug.
- A newly created restaurant gets an empty menu. Casa Lume seed data is no longer the default.
- Normal workspace and demo use separate menu data paths. The Casa Lume sample loads only through the explicit `/demo` route.
- Studio displays the restaurant's own name and city, not Casa Lume branding.
- Restaurant menu preview at `/menu` renders the current restaurant profile and menu, without demo hero imagery or demo copy.
- Menu editor supports add/edit/delete, availability, reordering, duplication, themes and JSON backup/restore.
- Restaurant-owned category management is implemented in source: add/remove categories, duplicate-name validation, and protection against deleting categories still used by dishes or the final category.
- Guest preview uses the restaurant's own categories. New dishes default to the first configured category.
- Responsive first-run setup is included.
- Browser-local snapshot storage uses schema v3. Profile, categories, theme and menu are local to the current device.

## What is not ready yet

- No real authentication, restaurant accounts, cloud database, cross-device synchronization or tenant isolation.
- No public publishing, working public slug, QR generation, revision history or rollback.
- The reserved slug is not a public URL yet.
- Restaurant-managed category CRUD and profile settings still need to be built.
- Adaptive layout is deterministic rules, not an LLM-generated design.
- No billing/payment integration.
- No completed real-device visual QA pass.

**Do not use the current local-first prototype as the only copy of an operational restaurant menu.** Cloud persistence, access control, backups, publishing and offline conflict handling must be implemented and acceptance-tested first.

## Verification

- [CI run #200](https://github.com/kirice/generative-menu/actions/runs/49225045722) passed: unit tests, TypeScript, Vite production build, SPA fallback and artifact upload.
- Restaurant app Production deployment is READY on commit `2f0d6f8fe62feb4ab3ee14f912e42fb3742be429`: [Vercel deployment](https://vercel.com/kirices-projects/generative-menu-app/CPkbkLj4GjXzf7wHTQktVd9nXDwg). This is the build with clean setup, empty menu and separate real-menu preview; category-management changes have not yet been deployed.
- HTTP 200 verified for app `/`, `/studio`, `/menu` and `/demo`.
- The production JS bundle contains first-run setup and empty-menu state; the previous demo-first Studio label is absent.
- Latest source commit after test-only assertion update: [`12e65a8`](https://github.com/kirice/generative-menu/commit/12e65a8487ede2f1df30d143fec4c463b63aef70).

## Source and infrastructure boundaries

- [Private source repository](https://github.com/kirice/generative-menu) — source remains private.
- [Development handoff](https://github.com/kirice/generative-menu/blob/main/AI_HANDOFF.md) — architecture and current engineering notes.
- No existing Supabase projects were changed or repurposed.
- A manual Vercel deployment attempt was temporarily blocked by the free daily deployment cap (HTTP 402, retry after 24 hours). No paid plan or billing setting was changed. Do not retry until the quota window resets.
- No paid service or billing plan was activated.

## Next steps

1. Restaurant profile/settings and restaurant-managed categories.
2. Secure cloud persistence, authentication and tenant isolation, using free infrastructure where practical.
3. Real publishing, public restaurant URLs, QR export and versioned snapshots.
4. Return to the demo and polish it only after the normal product works end-to-end.
