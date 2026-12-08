# Security policy

## Supported versions

| Version | Supported |
| --- | --- |
| The `develop` branch (staging) | Yes |
| Production deploys from `v*` tags on `main` | Yes |
| Anything older than the current production tag | No |

The app is a single-admin site. There is no public registration. Treat admin credentials, `BETTER_AUTH_SECRET`, `DATABASE_URL`, Resend keys, and R2 credentials as secrets.

## Reporting a vulnerability

Please report privately. Do not open a public GitHub issue, and do not post exploit details in a pull request.

Use GitHub private vulnerability reporting:

[https://github.com/Hum2a/Baseer-Portfolio/security/advisories/new](https://github.com/Hum2a/Baseer-Portfolio/security/advisories/new)

If you cannot use that form, contact [Humza Butt (@Hum2a)](https://github.com/Hum2a) on GitHub.

Include what you found, the environment (local, staging, or production), and a minimal way to reproduce it. Redact tokens, passwords, and connection strings.

You can expect an acknowledgement within 7 days, and a follow-up once the report has been confirmed or ruled out. Please give the maintainer a chance to ship a fix before disclosing the details publicly.

## Out of scope

- Issues that require a stolen admin password or an already leaked `.env` file
- Volumetric denial of service against Cloudflare or Neon
- Missing rate limits on the public analytics beacon, unless the report shows a concrete data leak
- Social-engineering of the site owner

## Hardening notes for operators

- Rotate `BETTER_AUTH_SECRET` and the admin password if either may have leaked. Re-seed or update the credential, then invalidate existing sessions.
- Keep Worker secrets in Cloudflare (`npm run secrets:sync:*`) and GitHub Actions secrets. Do not commit them.
- Public content routes must keep filtering unpublished rows. Row-level security is not a substitute for that filter on the owner connection.
