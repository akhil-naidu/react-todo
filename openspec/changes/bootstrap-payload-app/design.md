# Design: Bootstrap Payload app

## Context

Greenfield repo. Human wants Payload as the backend, local data, and native email/password for the admin. Stage 1 is a thin slice so later OpenSpec changes can add public auth, todos, and tiers.

## Goals / Non-Goals

- Goals: one `pnpm dev` process; SQLite file; `/admin` first-user + login; `/` shows `Todo`.
- Non-Goals: everything listed in the proposal Non-goals and `docs/superpowers/ROADMAP.md` stages 2–4.

## Decisions

- **Decision:** Payload 3 blank template + SQLite (`@payloadcms/db-sqlite`).
  - Alternatives: Mongo (`@payloadcms/db-mongodb`) — rejected for Stage 1 because it needs a running Mongo process. Frontend-only localStorage — rejected because it drops Payload.
- **Decision:** Official create command, not hand-rolled Next + Payload.
  - `pnpx create-payload-app@latest -t blank --db sqlite --db-accept-recommended --use-pnpm`
  - Run in a way that leaves files in this repo root (temp dir + move, or `.` if the CLI allows an existing folder). Do not nest a second git root if avoidable.
- **Decision:** Env names from current Payload docs: `PAYLOAD_SECRET`, `DATABASE_URL=file:./payload.db` (or the CLI slug file). Not `DATABASE_URI`.
- **Decision:** `admin.user` stays the `users` collection with `auth: true`.
- **Decision:** Next 16.2.6+ as pinned by the blank template; do not bump Next independently.

## Technical approach

1. Query Context7 `/payloadcms/payload` again at apply time for the exact CLI flags.
2. Scaffold blank + SQLite.
3. Confirm `payload.config.ts` uses `sqliteAdapter({ client: { url: process.env.DATABASE_URL } })`.
4. Confirm `src/app/(frontend)/page.tsx` (or equivalent) renders the text `Todo`.
5. Confirm `.gitignore` includes `.env` and SQLite artifacts.
6. `pnpm dev` and verify `/` and `/admin`.

## Risks / Trade-offs

- **CLI defaults to Mongo** → always pass `--db sqlite`.
- **SQLite path is CWD-relative** → run `pnpm dev` from the repo root.
- **Leftover `.db` with a user** → first-user screen is skipped; delete the file to re-test create-first-user.
- **Existing non-empty repo** → `create-payload-app` may refuse `.`; use a temp directory and move files, preserving `openspec/`, `.cursor/`, `docs/`, `AGENTS.md`.

## Migration Plan

None. First app scaffold. Rollback: delete generated app files; keep AI-ready docs.

## Open Questions

None for Stage 1. Mongo remains a future change if the human wants it later.
