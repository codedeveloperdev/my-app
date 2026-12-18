# Setup

The project is scaffolded but not yet connected to your Cloudflare account or GitHub repo. Follow these steps once.

## 1. Log in to Cloudflare

```powershell
npx wrangler login
```

This opens a browser to authorize Wrangler on this machine.

## 2. Create the D1 database

```powershell
npx wrangler d1 create my-app-db
```

Say **yes** when Wrangler offers to add the binding to `wrangler.jsonc`. If you decline, copy the block from the comment in `wrangler.jsonc` into the config and set the binding name to `DB` and the `database_id` to the ID printed by the command.

Regenerate types after the config changes:

```powershell
npm run cf-typegen
```

Apply the schema locally, then remotely:

```powershell
npx wrangler d1 execute my-app-db --local --file=./schema.sql
npx wrangler d1 execute my-app-db --remote --file=./schema.sql
```

## 3. Git identity

The repo was initialized, but Git has no `user.name` / `user.email` configured. Set them before the first commit:

```powershell
git config user.name "Your Name"
git config user.email "you@example.com"
```

## 4. GitHub secrets

In the GitHub repo, go to **Settings → Secrets and variables → Actions** and add:

- `CLOUDFLARE_API_TOKEN` — a Cloudflare API token with Pages/Workers/D1 edit permissions (least privilege you can).
- `CLOUDFLARE_ACCOUNT_ID` — your Cloudflare account ID.

## 5. Deploy

Push to `main`. The workflow in `.github/workflows/deploy.yml` runs `npm ci`, `npm run build`, then `wrangler pages deploy dist --project-name=my-app`. The first deploy creates the Pages project; you'll get a free `*.pages.dev` URL.

Local deploy alternative:

```powershell
npm run deploy
```

## 6. Free-tier guardrails

- Leave observability unconfigured unless you've checked current Workers Logs pricing.
- Stay under 100,000 requests/day and index filtered D1 columns to avoid scanning too many rows.
- Keep `.dev.vars`, `.env`, `.wrangler/`, `dist/`, and `node_modules/` out of Git (already in `.gitignore`).
