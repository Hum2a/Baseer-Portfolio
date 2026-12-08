# Development

Local workflow for Baseer Portfolio. Architecture and deploy steps live in [ARCHITECTURE.md](./ARCHITECTURE.md) and [DEPLOYMENT.md](./DEPLOYMENT.md).

## Layout

The npm workspaces are `apps/web`, `apps/api`, and `packages/shared`. Turborepo runs `dev`, `build`, `check`, and `test` across them.

`apps/web` is the only deployable package. Its Worker (`src/worker.ts`) imports the Hono app from `@baseer-portfolio/api`. Shared Zod schemas are `@baseer-portfolio/shared`.

Two processes are required for a full local session:

| Process | Command | Port |
| --- | --- | --- |
| Vite SPA | `npm run dev` | 5173 |
| Worker + API | `npm run dev:worker` | 8787 |

Vite proxies `/api` to port 8787. Open the site on 5173 so cookies and the API share an origin during normal browsing. Wrangler on 8787 is the API the proxy targets.

## First-time setup

```bash
npm install
npm run setup
```

Set `DATABASE_URL` in `.env` to a Neon (or other Postgres) connection string, then run `npm run setup` again. Setup copies example files, fills a `BETTER_AUTH_SECRET` when missing, and mirrors values into `apps/web/.dev.vars`. It leaves existing env files in place.

```bash
npm run db:migrate
npm run db:seed
```

Migrations are plain SQL in `apps/api/drizzle` (`0000_init.sql` through `0005_visual_cms.sql`). Seed creates the admin user from `ADMIN_EMAIL` / `ADMIN_PASSWORD` and starter marketing content. Re-running seed updates the password hash from the current env.

`OWNER_ID` (default `seed-user-baseer`) must match the Better Auth user id and the `owner_id` on content rows. Public reads still filter `published = true` in route handlers.

## Day-to-day checks

```bash
npm run check       # tsc --noEmit in each package
npm test            # Vitest
npm run test:rls    # RLS schema and isolation tests
npm run db:rls:check
npm run doctor      # layout and env-file sanity checks
npm run test:e2e    # Playwright; needs the app reachable as the config expects
npm run ship-it     # check + test + build
```

CI (`.github/workflows/ci.yml`) runs `rules:sync`, `doctor`, `check`, `test`, and `build` on pull requests and on pushes to `main` and `develop`.

## Conventions

- TypeScript strict mode. Database access in routes goes through Drizzle.
- Admin mutations use `requireAdmin` and `withOwnerRls`. Do not relax RLS so anonymous requests can read unpublished rows.
- File access goes through `apps/api/src/lib/r2.ts`.
- Factories are per request: `createDb(env)`, `createAuth(env)`, `createApp()`. Avoid module-level env singletons.
- npm script names are `<domain>:<action>` (`db:migrate`, `secrets:sync:staging`). Aggregate commands (`dev`, `test`, `build`) stay short.
- Markdown from the CMS is sanitised when it is rendered.
- Drag-reorder writes a full `display_order` resequence on drop.
- One Worker only. Do not add a Cloudflare Pages project or a second API hostname.

Coding agents should follow [AGENTS.md](../AGENTS.md) and `.cursor/rules`. After editing those rules, run `npm run rules:sync`.

## Env files you should not commit

`.gitignore` ignores `.env`, `.env.staging`, `.env.production`, `.env.cloudflare`, and `apps/web/.dev.vars`. The `*.example` templates are the only env files that belong in git. `npm run secrets:show:*` prints key names, not values, before a sync.
