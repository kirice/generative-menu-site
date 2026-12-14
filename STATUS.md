# Generative Menu — live development status

**Last checked:** 14 December 2026  
**Testable preview:** https://kirice.github.io/generative-menu-site/  
**Published build:** restaurant-editor build from main commit `4bc8e9429d0d88a38942745a63c7634bcb1c07ec` (89 tests passing; product build passing).
**Current priority:** finish the normal restaurant application first. The marketing site is only a presentation surface; the Casa Lume demo is secondary.

## Product separation

- **Marketing website:** https://generative-menu.vercel.app/
- **Restaurant application:** https://generative-menu-app.vercel.app/
- The restaurant application is a separate installable PWA. Its menu editor and guest preview are not the marketing website or Casa Lume demo. A GitHub Pages preview of the restaurant setup/editor is available at https://kirice.github.io/generative-menu-site/ .

## Normal restaurant app — implemented in source

- First-run setup creates an empty restaurant workspace.
- Casa Lume sample data is isolated to the explicit /demo route.
- Menu editor supports add/edit/delete, availability, reordering, duplication, themes and JSON backup/restore.
- Restaurant-owned categories and guest preview are implemented.
- Studio includes a live multi-dish menu composition preview with editorial, catalogue and gallery presets.
- A strict proposal validator ensures generated layouts can only arrange known product IDs and supported visual roles. Prices, dish facts, allergens, nutrition and availability remain sourced from trusted restaurant records.

## Real AI integration — implemented in source, activation pending

- The normal Studio now has a "Собрать с ИИ" action.
- A server-side Vercel Function calls OpenRouter using the free-only openrouter/free model router. No paid model or paid fallback is requested.
- The model receives only IDs, names, categories, short descriptions and the featured flag. Price, image URLs, allergens, kcal and availability are excluded.
- Model output is validated before it can affect the composition preview. It cannot change menu records.
- Owner access code and model selection have been configured as server-side Vercel environment variables.
- **One provider secret is still missing:** OPENROUTER_API_KEY. Until it is added to the app's Vercel Production environment, the endpoint stays disabled and returns a configuration error.
- This is a private pilot, not production SaaS authentication: the owner code is shared and the current rate limiter is best-effort per serverless instance. Do not onboard multiple restaurants until durable auth, tenant isolation and global rate limits are implemented.

## What is not ready yet

- Latest source has not been deployed to the production app.
- No full restaurant account system, durable cloud database, cross-device synchronization or tenant isolation.
- No public publishing, working public slug, QR generation, revision history or rollback.
- No globally durable rate limits or production-grade owner authentication.
- No billing/payment integration.
- No completed real-device visual QA pass.

**Do not use the local-first prototype as the only copy of an operational restaurant menu.** Cloud persistence, access control, backups, publishing and offline conflict handling must be implemented and acceptance-tested first.

## Verification

- [CI run #243](https://github.com/kirice/generative-menu/actions/runs/49232047273) passed: **85/85 tests**, TypeScript check, Vite production build, SPA fallback preparation and artifact upload.
- The latest source commit is [999c1cd](https://github.com/kirice/generative-menu/commit/999c1cddfc1fe0f8ffef9d43482d3b5a441552be).
- Vercel's latest app deployment is still an older failed build on commit 118e202; the previous READY rollback candidate is commit f774fc4. No current production deployment contains the AI endpoint or latest Studio changes.
- A Vercel deployment API attempt previously hit the free daily deployment quota (HTTP 402). No paid plan or billing setting was changed. Do not claim the new code is live until a READY deployment with the latest source SHA is verified.

## Source and infrastructure boundaries

- [Private source repository](https://github.com/kirice/generative-menu) — source remains private.
- [Development handoff](https://github.com/kirice/generative-menu/blob/main/AI_HANDOFF.md) — architecture and current engineering notes.
- No existing Supabase projects were changed or repurposed.
- No paid service or billing plan was activated.

## Next steps

1. Add the OpenRouter API key as a sensitive server-side environment variable in the restaurant app's Vercel project. Do not put it in frontend variables or source code.
2. Deploy the latest source after the Vercel free deployment quota allows it; verify the API route and test a real free-model request.
3. Build durable authentication, tenant isolation, persistent storage and global rate limits before any public multi-restaurant launch.
4. Add AI proposal comparison, accept/reject and human-locked composition controls.
5. Return to marketing/demo polish only after the normal product works end-to-end.
