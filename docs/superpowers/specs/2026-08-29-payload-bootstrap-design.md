# Payload bootstrap (Stage 1) design

Date: 2026-08-29  
OpenSpec change: `openspec/changes/bootstrap-payload-app/`  
Status: written for human review — not implemented

## Problem

The repo is empty except AI tooling. We need a Payload-backed app the human can open, create an admin user, and see a public page that says `Todo`. Later stages (public login, todos, free/pro) must not land in this change.

## Approaches

### A. Payload 3 + SQLite (recommended)

`create-payload-app` blank template, `--db sqlite`, `@payloadcms/db-sqlite`, `DATABASE_URL=file:./….db`.

- Pros: no Docker, Atlas, or extra process; official adapter; matches “local storage / local SQLite”.
- Cons: file-CWD gotcha if commands run from another directory.

### B. Payload 3 + MongoDB

`mongooseAdapter` and a local or Atlas `DATABASE_URL`.

- Pros: easy if Mongo is already running; official default in some CLI prompts.
- Cons: extra service; CLI defaults to Mongo and will surprise a local-only demo.

### C. Frontend-only (localStorage / embedded SQLite, no Payload)

- Pros: fastest UI.
- Cons: rejects the founding requirement (Payload native auth and admin).

**Decision:** Approach A. Mongo is a later adapter-swap change if we need it. Approach C is out.

## Architecture

One Next.js 16 app (Payload 3.88.x train). Route groups:

- `src/app/(payload)/` — admin, REST, GraphQL
- `src/app/(frontend)/` — public page whose visible title/text is `Todo`

Native `users` collection with `auth: true`. Admin user collection is `users`. No custom login UI in Stage 1.

## Success criteria

1. `pnpm dev` serves `http://localhost:3000` and `http://localhost:3000/admin`.
2. Empty SQLite → `/admin` shows create-first-user (email + password).
3. After that user exists → `/admin` shows login; valid credentials enter the admin.
4. `/` shows the word `Todo` without being logged in.
5. `.env` is gitignored; `*.db` is gitignored.

## Non-goals (later roadmap)

Frontend auth, todos collection, free/pro toggle, payments, OAuth, Mongo, Docker, email verification.

## Sources

- Context7 `/payloadcms/payload` (create-payload-app, `sqliteAdapter`, `auth: true`, `/admin` first-user redirect)
- Official Payload installation and SQLite adapter docs
- Research agents: [Payload setup](81257e41-c078-4a92-bf36-b25d1beb4b3b), [OpenSpec init](78c0db6f-efed-45eb-984b-0c925d7cd843), [AI-ready layout](a167f0bc-d05b-4341-9fb8-c4ae31f21da5)
