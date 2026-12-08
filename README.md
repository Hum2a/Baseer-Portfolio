# Baseer Portfolio

A marketing CV and case-study site for Baseer, with a single-admin visual CMS and first-party analytics on one Cloudflare Worker.

[![CI](https://img.shields.io/github/actions/workflow/status/Hum2a/Baseer-Portfolio/ci.yml?branch=develop&label=CI)](https://github.com/Hum2a/Baseer-Portfolio/actions/workflows/ci.yml)
[![Node](https://img.shields.io/badge/node-22-339933)](./.nvmrc)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6)](./tsconfig.base.json)

Public pages cover home, about, contact, and sector work in automotive, charity, and education. The same origin serves the React app and the Hono API. Content is edited in **Studio** at `/admin/studio` after a Better Auth login. There is no public sign-up.

**Live:** [baseer.co.uk](https://baseer.co.uk) · **Staging:** [staging.baseer.co.uk](https://staging.baseer.co.uk)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Security](#security)
- [Licence](#licence)
- [Contact](#contact)

## Features

- Public marketing pages rendered from a document tree (frames, stacks, grids, text, media, and bound components), with case-study detail at `/work/:slug`.
- Sector indexes for automotive, charity, and education, plus testimonials, a skills matrix, a career timeline, and site navigation that can be reordered in admin.
- **Studio**, a canvas editor with layers, inspector, undo, preview, and draft/publish revisions. A legacy page-block builder remains under `/admin/pages`.
- Single admin account (email and password). Admin API routes require a session, and content tables use Postgres row-level security keyed to that user.
- Media uploads to Cloudflare R2 (presigned PUT, or a Worker proxy when S3 credentials are not set).
- First-party page-view analytics (`POST /api/analytics/beacon`) and an admin summary. No third-party analytics product.
- Optional contact-form delivery through Resend, design-system tokens, and theme switching (light, dark, and additional palettes).
- SEO: the Worker injects Open Graph tags into HTML navigations and serves a sitemap built from published case studies.

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 19, Vite, React Router 7, Tailwind CSS v4, Motion |
| API | Hono, mounted at `/api` on the same Worker |
| Data | Neon Postgres, Drizzle ORM, row-level security |
| Auth | Better Auth (email/password) at `/api/auth` |
| Files | Cloudflare R2 |
| Hosting | One Cloudflare Worker (Static Assets + Worker script) |
| Monorepo | npm workspaces and Turborepo |
| Tests | Vitest, Playwright smoke tests |

Shared request and content schemas live in `packages/shared` (Zod).

## Getting started

### Prerequisites

- Node.js 22 (see `.nvmrc`; Node 20 or newer is the engine range)
- npm 11 (the repo pins `packageManager` in `package.json`)
- A Postgres database. Local development expects a Neon connection string in `DATABASE_URL`.

Use npm only. This repo is not set up for pnpm or yarn.

### Install

```bash
git clone https://github.com/Hum2a/Baseer-Portfolio.git
cd Baseer-Portfolio
npm install
npm run setup
```

`npm run setup` copies the example env files (it will not overwrite ones that already exist), generates a `BETTER_AUTH_SECRET` when one is missing, and syncs Cursor rules. It does not print secret values.

### Environment variables

Edit the files setup created. Put real values only on your machine. None of these files are committed.

| Variable | Where | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `.env`, `apps/web/.dev.vars` | Postgres connection string |
| `BETTER_AUTH_SECRET` | `.env`, `apps/web/.dev.vars` | Session signing secret (long random string) |
| `ADMIN_EMAIL` | `.env` | Seeded admin address |
| `ADMIN_PASSWORD` | `.env` | Seeded admin password |
| `ADMIN_NAME` | `.env` | Display name stored for the admin user |
| `OWNER_ID` | `.env` | Admin user id; must match content `owner_id` |
| `APP_URL` | `.env` | Public origin (`http://localhost:5173` locally) |
| `RESEND_API_KEY` | `.env` | Optional. Contact form email |
| `VITE_API_BASE` | `apps/web/.env` | API prefix, usually `/api` |
| `NODE_ENV` | `.env` | `development` locally |

Templates: [`.env.example`](./.env.example), [`apps/web/.dev.vars.example`](./apps/web/.dev.vars.example), [`apps/web/.env.example`](./apps/web/.env.example).

If `DATABASE_URL` is still the placeholder, set a real Neon URL and run `npm run setup` again so `.env` and `apps/web/.dev.vars` stay in sync. Worker vars such as `APP_URL`, `OWNER_ID`, and `ADMIN_EMAIL` for deployed environments are in `apps/web/wrangler.toml`, not uploaded as secrets.

Optional R2 S3 credentials (`R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`) are documented in [`.env.staging.example`](./.env.staging.example). Without them, uploads go through the Worker proxy.

### Database and run

```bash
npm run db:migrate
npm run db:seed
npm run dev
```

In a second terminal:

```bash
npm run dev:worker
```

- Site: [http://localhost:5173](http://localhost:5173) (Vite proxies `/api` to the Worker)
- API and Worker: [http://localhost:8787](http://localhost:8787)
- Admin: [http://localhost:5173/admin/login](http://localhost:5173/admin/login)

Seed reads `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `.env` and creates the single admin credential. Studio is at `/admin/studio`.

Health check: `GET /api/health`.

## Scripts

Root scripts delegate into workspaces with Turborepo where that fits.

| Command | What it does |
| --- | --- |
| `npm run setup` | Create local env files and sync agent rules |
| `npm run dev` | Vite dev server on port 5173 |
| `npm run dev:worker` | Wrangler dev server for the API on port 8787 |
| `npm run check` | Typecheck every package |
| `npm test` | Vitest |
| `npm run test:e2e` | Playwright smoke tests (`apps/web`) |
| `npm run test:rls` | RLS isolation tests |
| `npm run db:migrate` | Apply SQL migrations in `apps/api/drizzle` |
| `npm run db:seed` | Seed admin user and starter content |
| `npm run db:rls:check` | Confirm RLS is enabled and policies exist |
| `npm run doctor` | Sanity-check the repo layout and env files |
| `npm run ship-it` | `check`, test, and build |
| `npm run build` | Production build of the SPA |
| `npm run deploy:staging` | Build and `wrangler deploy --env staging` |
| `npm run deploy:production` | Build and `wrangler deploy --env production` |
| `npm run secrets:show:staging` | Print which staging secret names would upload |
| `npm run secrets:sync:staging` | Push staging Worker secrets from `.env.staging` |
| `npm run secrets:show:production` | Print which production secret names would upload |
| `npm run secrets:sync:production` | Push production Worker secrets from `.env.production` |
| `npm run rules:sync` | Regenerate `.cursor/rules` from the canonical sources |
| `npm run loc` / `npm run stats` | Local line-count and repo stats |

Day-to-day checks:

```bash
npm run check
npm test
npm run doctor
```

## Project structure

```
apps/web            React SPA, Vite, and the only deployable Worker
  src/worker.ts     Routes /api, sitemap, and HTML meta injection
  src/studio        Visual CMS
  src/pages         Public and admin screens
  e2e               Playwright smoke tests
apps/api            Hono routes, Drizzle schema, migrations, R2 helpers
  drizzle           SQL migrations (0000 through 0005)
packages/shared     Zod schemas and shared types
docs                Architecture, development, deployment, RLS
scripts             setup, doctor, secrets sync, rules sync
.github/workflows   CI, staging deploy, production deploy
```

`apps/api` is a library imported by the Worker. It is not deployed on its own.

## Deployment

Staging deploys when `develop` is pushed. Production deploys when a `v*` tag is pushed. Both workflows deploy the Worker from `apps/web` only.

| | Staging | Production |
| --- | --- | --- |
| Git | `develop` | tag `v*` on `main` |
| Site | `staging.baseer.co.uk` | `baseer.co.uk` |
| Worker | `baseer-portfolio-staging` | `baseer-portfolio` |
| Neon branch | `staging` | `main` |
| R2 bucket | `baseer-portfolio-staging` | `baseer-portfolio` |

Before a deploy can log in or record analytics, migrate and seed that Neon branch, then sync secrets. Required Worker secrets are `DATABASE_URL` and `BETTER_AUTH_SECRET`. `RESEND_API_KEY` and `R2_*` are optional.

```bash
cp .env.cloudflare.example .env.cloudflare   # CLOUDFLARE_API_TOKEN, CLOUDFLARE_ACCOUNT_ID
cp .env.staging.example .env.staging         # DATABASE_URL, BETTER_AUTH_SECRET
npm run secrets:show:staging
npm run secrets:sync:staging
```

Production uses `.env.production` and `npm run secrets:sync:production`.

GitHub Actions needs `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. Details, Hyperdrive, and the manual path are in [docs/DEPLOYMENT.md](./docs/DEPLOYMENT.md).

## Documentation

| Guide | Contents |
| --- | --- |
| [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) | Request path, packages, auth, Studio, media |
| [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md) | Local workflow, tests, conventions |
| [docs/DEPLOYMENT.md](./docs/DEPLOYMENT.md) | Environments, secrets, CI/CD |
| [docs/RLS.md](./docs/RLS.md) | Row-level security and how admin queries set the role |
| [docs/PACKAGING.md](./docs/PACKAGING.md) | Notes for a future multi-tenant packaging effort |
| [AGENTS.md](./AGENTS.md) | Rules for coding agents working in this repo |

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening one. Please also follow the [code of conduct](./CODE_OF_CONDUCT.md).

The default branch is `develop`. Production history lives on `main` and is published by version tags.

## Security

Report vulnerabilities privately. See [SECURITY.md](./SECURITY.md). Do not open a public issue for a security report, and do not commit `.env`, `.dev.vars`, or API tokens.

## Licence

This repository does not currently include a licence. All rights reserved by the copyright holder until one is added. If you need permission to use the code, ask [Humza Butt](https://github.com/Hum2a) first.

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a)

Questions about running the project: [SUPPORT.md](./SUPPORT.md).
