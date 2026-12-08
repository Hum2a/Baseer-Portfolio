# Changelog

All notable changes to Baseer Portfolio are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) once releases are tagged.

There are no `v*` tags yet. Everything below shipped on `develop` as **0.1.0**. Dates are the commit dates on that branch.

## [Unreleased]

## [0.1.0] - 2026-07-21

### Added

- Initial marketing site: React 19 SPA, Hono API, Neon Postgres via Drizzle, and a single Cloudflare Worker with static assets (`0ce12a3`).
- Public case studies, testimonials, skills, timeline, site settings, and R2 media uploads.
- Better Auth email/password admin login, session-gated admin routes, and first-party page-view analytics (`91aa024`).
- Example env files and a Cloudflare secrets sync script for staging and production (`c5e6282`).
- Worker observability (logs) for staging and production (`92fe407`).
- HTML navigation handling with Open Graph injection, HEAD support, and a short cache TTL (`35dbcc8`).
- Favicon, apple touch icon, and theme-color metadata (`ba295df`).
- Motion transitions and interactive motion components (`45f33f8`).
- Optional `RESEND_API_KEY` for contact forms, wired through env templates and secrets sync (`6916f9e`).
- CMS builder: site settings, sectors, pages, and page blocks, with admin navigation and page editing (`06b2a54`).
- Visual CMS (Studio): documents, revisions, design system, media library, forms, integrations, experiments, and role sketches (`06b1988`).
- Dynamic favicon from the media library in site settings (`bae0418`).

### Changed

- Atomic migration transactions (`0956268`).
- Auth session factory renamed and pooled so auth routes clean up database connections (`a3043ae`).
- Theme tokens documented for the frontend; Better Auth infra dependency added (`3ef6760`).
- Password field on the admin login screen can be shown or hidden (`4a59777`).
- RLS: `authenticated` can be granted to the connecting role, and `SET LOCAL ROLE` runs inside a savepoint so a permission failure does not abort the transaction (`c34e646`).

[Unreleased]: https://github.com/Hum2a/Baseer-Portfolio/compare/bae0418...HEAD
[0.1.0]: https://github.com/Hum2a/Baseer-Portfolio/compare/0ce12a3...bae0418
