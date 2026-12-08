# Support

Baseer Portfolio is a marketing site with a small admin surface. This page is how to get help with the codebase.

## Look here first

- [README](./README.md) — install, environment variables, and scripts
- [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md) — local Vite and Worker workflow
- [docs/DEPLOYMENT.md](./docs/DEPLOYMENT.md) — staging, production, and secrets
- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — how requests are routed
- `npm run doctor` — checks that env files and workspace layout are present

The usual local failure is a placeholder `DATABASE_URL`. Set a real Postgres URL, run `npm run setup` again, then `npm run db:migrate` and `npm run db:seed`.

## Questions and bugs

- Usage questions and setup problems: open a [GitHub issue](https://github.com/Hum2a/Baseer-Portfolio/issues/new/choose) and fill in the template.
- Something is broken: use the bug report template and include the command, the error, and whether it was local, staging, or production.
- A new capability: use the feature request template.

Do not paste connection strings, `BETTER_AUTH_SECRET`, API tokens, or admin passwords into an issue.

## Security

Vulnerabilities are reported privately. Follow [SECURITY.md](./SECURITY.md).

## Live sites

- Production: [https://baseer.co.uk](https://baseer.co.uk)
- Staging: [https://staging.baseer.co.uk](https://staging.baseer.co.uk)

Staging tracks `develop`. Production updates when a `v*` tag is pushed. Content on those sites is edited in Studio (`/admin/studio`), not by editing React pages for every copy change.

## Maintainer

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a). There is no paid support channel for this repository.
