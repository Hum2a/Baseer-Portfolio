# Contributing

Thanks for helping with Baseer Portfolio. This document covers how to propose a change. Behaviour and local setup are in the [README](./README.md) and [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md).

## Ground rules

- Be respectful. The [code of conduct](./CODE_OF_CONDUCT.md) applies to issues, pull requests, and reviews.
- Open a [bug report](./.github/ISSUE_TEMPLATE/bug_report.yml) or [feature request](./.github/ISSUE_TEMPLATE/feature_request.yml) before a large change, so the approach can be agreed.
- Security issues go through [SECURITY.md](./SECURITY.md), not a public issue.
- Do not commit secrets, `.env` files, `.dev.vars`, database URLs, or Cloudflare tokens.
- Keep pull requests focused. Unrelated refactors make review harder.

This is a single-tenant marketing site. Changes that add multi-tenant billing, a second Worker, or Cloudflare Pages are out of scope unless the maintainer asks for them. See [docs/PACKAGING.md](./docs/PACKAGING.md).

## Setup

You need Node.js 22 and npm. Then:

```bash
npm install
npm run setup
# set DATABASE_URL, then:
npm run setup
npm run db:migrate
npm run db:seed
npm run dev
```

Run `npm run dev:worker` in another terminal. Admin login is `/admin/login`.

## Making a change

1. Branch from `develop`.
2. Keep TypeScript strict. Prefer Drizzle over raw SQL in route handlers.
3. Content tables need `owner_id` and row-level security before a route reads or writes them. Admin handlers call `withOwnerRls`. Public handlers filter `published = true` and do not bypass that filter.
4. Update docs when a command, env var, or deploy step changes.
5. Run the checks that match your change:

```bash
npm run check
npm test
npm run doctor
```

Use `npm run test:rls` when you touch policies or `withOwnerRls`. Use `npm run test:e2e` when you change a public or admin flow Playwright already covers. `npm run ship-it` is the full check, test, and build.

## Pull requests

Use the pull request template. Describe what changed and how you verified it. Screenshots help for UI work.

CI runs on every pull request: rules sync, doctor, typecheck, unit tests, and build. It needs a clean `npm ci`.

The default branch is `develop`. Pushes to `develop` deploy staging. Tags named `v*` deploy production. Do not tag a release unless you intend that deploy.

## Coding agents

If you use an agent in this repo, [AGENTS.md](./AGENTS.md) and `.cursor/rules` are the project rules. After editing those rule files, run `npm run rules:sync`.

## Maintainer

Humza Butt ([@Hum2a](https://github.com/Hum2a)) reviews changes. `.github/CODEOWNERS` requests that review on every path.
