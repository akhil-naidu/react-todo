# Change: Bootstrap Payload app with SQLite and a Todo shell

## Why

The repository has no application. We need a running Payload CMS 3 app so the human can connect a local database, create an admin user, and see a public page that says `Todo`. That is the foundation for later auth, todos, and tiers.

Superpowers design: `docs/superpowers/specs/2026-08-29-payload-bootstrap-design.md`

## What Changes

- Scaffold an official Payload 3 blank Next.js app in this repo (not a second package).
- Use the SQLite adapter and a local file database.
- Enable Payload native email/password on `users` and keep the admin panel at `/admin`.
- Keep a public frontend route whose visible text is `Todo`.
- Add env and gitignore so secrets and `*.db` files are not committed.

## Non-goals

- Public (non-admin) login or registration UI
- Todos collection, CRUD, or any 5-item cap
- Free/pro tier field or toggle
- MongoDB, Postgres, Turso, D1, or Docker
- OAuth, SMTP, payments, RBAC beyond default admin users
- A separate frontend app or monorepo

## Impact

- Affected specs: `payload-bootstrap`, `frontend-shell` (new capabilities)
- Affected code: entire app tree after `create-payload-app` (currently none)
- Affected docs: `README.md` run instructions after apply
