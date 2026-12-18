# Project instructions

- Stack: Hono + TypeScript on Cloudflare Pages. Vite builds to `dist/`; Wrangler deploys it.
- Commands:
  - `npm run dev` — local dev server at http://localhost:8787
  - `npm run typecheck` — TypeScript check; run after code changes
  - `npm run build` — production build
  - `npm run deploy` — deploy (requires `wrangler login` or CI secrets)
  - `npm run cf-typegen` — regenerate binding types after config changes
- Database: D1 (SQLite). Binding name will be `DB` once configured in `wrangler.jsonc`.
- Keep schema changes in `schema.sql`; use D1 migrations before changing production schema.
- Always use prepared statements with `.bind()`; never interpolate user input into SQL.
- Secrets: `.dev.vars` locally (gitignored), Cloudflare secrets / GitHub Actions secrets remotely. Never commit secrets.
- Stay in free tiers: Pages Functions share Workers limits (100,000 requests/day; 10 ms CPU per invocation). D1 free: 5 GB, 10 databases, 5M rows read/day, 100,000 rows written/day.
- Observability is not configured. Do not enable it without checking current pricing.
- Keep the app on the free `*.pages.dev` domain; a custom domain is the first paid step.
