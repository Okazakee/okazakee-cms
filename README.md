<p align="center">
  <img src="src/app/public/title-cms.png" alt="Okazakee CMS" width="340" />
</p>

<p align="center">
  <strong>Content management for okazakee.dev</strong>
  <br />
  <a href="https://cms.okazakee.dev">cms.okazakee.dev</a> &nbsp;·&nbsp; renders
  on the public site <a href="https://github.com/Okazakee/okazakee-ws">okazakee-ws</a>
</p>

---

## Overview

The standalone, write-side content management system for
[okazakee.dev](https://okazakee.dev). It is a Next.js 16 application that
edits portfolio and blog content stored in a shared Supabase project, then
notifies the public website to refresh its caches.

Architecture:

```text
CMS (this repo) --writes--> Supabase <--reads-- Public website (okazakee-ws)
      |                          |
      +-- signed content event --+--> POST /api/internal/content-revalidate
```

- **Supabase** owns content, auth, storage and the allowlist.
- **This repo** owns editing, auth flows, uploads and revalidation events.
- **The public repo** owns rendering and caching. Revalidation uses
  `revalidateTag(tag, { expire: 0 })` for immediate expiry on external calls.

## Features

- **Auth:** GitHub OAuth and WebAuthn passkey sign-in, allowlist-gated by
  `cms_allowed_users` (email or GitHub username). There is no password
  credential. Adding an email user authorizes it first and then sends a
  Supabase invitation that ends at passkey enrollment. Every Server Action
  re-checks the role server-side.
- **Content sections:** Hero, Skills, Career, Blog, Portfolio, Contacts,
  Layout, and System (Resume PDFs, Request Form copy, Privacy Policy, Users).
- **Publishing:** individual Publish and Publish All require confirmation;
  Publish All keeps drafts that fail to commit.
- **Uploads:** images (JPEG, PNG, WebP, GIF, AVIF only) and PDF resumes, up
  to 10 MB. Uploads are validated by magic bytes and container completeness,
  stored under generated keys, and reject SVG/HTML spoofs. WebP is decoded,
  including every animation frame. AVIF conversion uses Sharp, and blur
  placeholders come from [blurkit](https://github.com/Okazakee/blurkit).
  Storage names and content types are generated and pinned, never taken from
  the uploaded filename.
- **Cache invalidation:** after a committed mutation, the CMS sends a signed
  HMAC-SHA256 event to the public site's
  `/api/internal/content-revalidate` with a replay window and fixed tag
  allowlist.

## Roles and permissions

`src/utils/cms/roles.ts` is the client-safe source of truth (`CmsRole`,
`isCmsRole`, `isCmsAdminRole`, `canManageCmsRole`, `canAssignCmsRole`).
Server Actions enforce permissions; database CHECK constraints and the
last-superadmin trigger act as backstops.

| Capability | editor | admin | superadmin |
| --- | --- | --- | --- |
| Blog/portfolio posts: read, create, update, delete, upload, batch publish; pick any profile as author | Yes | Yes | Yes |
| Global content: Hero, Skills, Career, Contacts, Layout, Resume, Privacy/i18n | No | Yes | Yes |
| Request inbox and visitor personal data | No | Yes | Yes |
| Directory: add/resend/remove editors and dummy authors; manage profiles | No | Yes | Yes |
| Assign `editor` | No | Yes | Yes |
| Assign `admin`, change or remove an admin | No | No | Yes |
| Grant, change or remove `superadmin` | No | No | No (SQL bootstrap only) |
| Own profile, passkeys, delete own account | Yes | Yes | Profile/passkeys only, no delete |

Detailed rules:

- Editorial collaboration is shared: all three roles can manage every post
  and choose any existing profile as author.
- An admin cannot mint another admin, modify an admin peer, touch a
  superadmin, or edit an arbitrary profile. Profile routes bind the target to
  an allowlist row (immutable GitHub ID, then verified email, then legacy
  handle only when no immutable ID exists).
- Dummy authors (`dummy-<uuid>@dummy.local`) are editor-only and cannot be
  promoted or counted as usable admins.
- No CMS path creates, changes, or removes a superadmin. The owner provisions
  that row out of band. A superadmin cannot delete its own account.
- The last superadmin can never be demoted or removed: a trigger takes an
  advisory transaction lock before counting. The last-admin guard in user
  management is an app-level check that excludes dummy rows.

## Getting started

Prerequisites: Bun 1.3+ and a Supabase project shared with the public site.

```bash
git clone https://github.com/Okazakee/okazakee-cms.git
cd okazakee-cms
bun install
cp .env.local.example .env.local   # fill in the values below
bun run dev
```

### Environment

Required values (see `.env.local.example`):

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Publishable key (`sb_publishable_...`) |
| `SUPABASE_SECRET_KEY` | Server-only secret key (`sb_secret_...`) |
| `CMS_PUBLIC_URL` | Canonical CMS origin for OAuth callbacks and invitation redirects |
| `NEXT_PUBLIC_SITE_URL` | Public site origin for generated asset and links |
| `NEXT_PUBLIC_LOCALES` / `NEXT_PUBLIC_DEFAULT_LOCALE` | Locale list and default |
| `WEBSITE_REVALIDATION_URL` | Public site `/api/internal/content-revalidate` endpoint |
| `WEBSITE_REVALIDATION_SECRET` | Must match the public site's `CONTENT_REVALIDATION_SECRET` |

**Development safety:** local development must read the `dev_staging` schema.
`public` holds production content. `src/config/shared.ts` falls back to
`public` when `NEXT_PUBLIC_SUPABASE_DB_SCHEMA` is unset, so put
`NEXT_PUBLIC_SUPABASE_DB_SCHEMA=dev_staging` in `.env.development.local`
(loaded before `.env.local`, ignored by builds) together with a local
`WEBSITE_REVALIDATION_URL`. Never run a blind `supabase db push` or migration
repair against the shared project; database checks are read-only. See
[AGENTS.md](AGENTS.md) for the full database, migration and deployment rules.

Additional notes:

- The Supabase project shares `auth.users` with the public site and with
  `dev_staging`. Local invitations create real Auth identities and send real
  mail; `cms_allowed_users` is per schema.
- Invitation delivery needs a custom SMTP server configured in Supabase.
  The built-in SMTP only reaches project team members at low rate.
- Production uses storage bucket `website`; development uses `website-dev`.
- Supabase Auth redirect URLs must include
  `https://cms.okazakee.dev/auth/callback`,
  `https://cms.okazakee.dev/auth/confirm`, and the local ports 3001
  equivalents.

## Routes

- `/`: dashboard, redirects to `/login` when unauthenticated
- `/login`: GitHub OAuth and passkey sign-in
- `/auth/github/start`, `/auth/callback`: GitHub OAuth start and callback
- `/auth/confirm`: public invitation landing
- `/auth/setup`: protected passkey enrollment after invitation

Only `/login`, `/auth/callback`, `/auth/github/start`, and `/auth/confirm`
are public. All other paths require a session. Legacy locale-prefixed URLs
redirect to the root paths.

## Commands

```bash
bun run dev          # development server on port 3001
bun run build        # production build
bun run start        # production server
bun run lint         # Biome lint
bun run test         # Vitest
bun run db:dev:check # read-only dev_staging migration check
```

Security floors: Next.js `>=16.4.1`, `sharp >=0.35.5`, Biome `2.6.3`. Keep
`bun.lock` in sync with `bun add`.

CI runs install, lint, test, build and `bunx tsc --noEmit` on `main` and pull
requests. Tests cover cache tags, invalidation descriptors, upload
validators, route matching, invitation flows, role helpers and PGlite schema
suites.

## Documentation

- [AGENTS.md](AGENTS.md): engineering conventions, security rules, database
  and migration procedure
- [docs/DESIGN.md](docs/DESIGN.md): design system canon
- [docs/TESTING.md](docs/TESTING.md): isolated integration and browser
  fixtures
- [docs/BACKFILL_PLAN.md](docs/BACKFILL_PLAN.md),
  [docs/BACKFILL_EXECUTOR.md](docs/BACKFILL_EXECUTOR.md): Markdown backfill
  planner and executor
- Production records:
  [deployment](docs/PRODUCTION_DEPLOYMENT_RECORD.md),
  [evidence](docs/PRODUCTION_EVIDENCE_RECONCILIATION.md),
  [Backup/restore](docs/PRODUCTION_BACKUP_RESTORE.md),
  [legacy retirement](docs/PRODUCTION_LEGACY_RETIREMENT.md),
  [markdown cutover](docs/PRODUCTION_MARKDOWN_CUTOVER.md),
  [open work](docs/PRODUCTION_OPEN_WORK_REGISTER.md)

## Origin and license

Extracted from `Okazakee/okazakee-ws` at commit `234b064` (2026-08-17) during
the CMS decoupling migration. MIT licensed; see [LICENSE](LICENSE).
