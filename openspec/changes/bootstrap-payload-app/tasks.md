# Tasks

## 1. Scaffold Payload blank + SQLite

- [ ] 1.1 Re-query Context7 `/payloadcms/payload` for `create-payload-app` SQLite flags
- [ ] 1.2 Scaffold with blank template and `--db sqlite` into this repo without deleting `openspec/`, `.cursor/`, `docs/`, `AGENTS.md`, or `README.md`
- [ ] 1.3 Confirm `package.json` depends on `payload` and `@payloadcms/db-sqlite` (same major, currently 3.88.x)
- [ ] 1.4 Confirm `payload.config.ts` uses `sqliteAdapter` and `process.env.DATABASE_URL`

## 2. Environment and gitignore

- [ ] 2.1 Ensure `.env` has `PAYLOAD_SECRET` (long random) and `DATABASE_URL=file:./payload.db` or the CLI-generated file URL
- [ ] 2.2 Keep `.env` out of git; keep `*.db`, `*.db-wal`, `*.db-shm` in `.gitignore`
- [ ] 2.3 Do not commit secrets or the SQLite file

## 3. Admin auth

- [ ] 3.1 Confirm `users` has `auth: true` and `admin.user` points at that slug
- [ ] 3.2 `pnpm dev` and open `http://localhost:3000/admin` with an empty DB
- [ ] 3.3 Create the first user with email and password
- [ ] 3.4 Log out and log back in with those credentials

## 4. Public Todo shell

- [ ] 4.1 Public `/` renders the visible text `Todo` without admin login
- [ ] 4.2 `(payload)` admin routes still work at `/admin`

## 5. Verify and stop

- [ ] 5.1 Record the two URLs and the first-user flow in `README.md`
- [ ] 5.2 Do not add todos, tiers, or public login
- [ ] 5.3 Request review before any commit
