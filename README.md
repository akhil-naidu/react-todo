# react-todo

Demo todo app built on **Payload CMS 3** and **Next.js**. Data lives in a local SQLite file. Auth is Payload native email/password. Free vs pro is a toggle with a 5-todo cap — no payments.

This repository is **AI-ready**. Application source is not scaffolded yet. Stage 1 is specified only.

## Make Cursor ready

1. Install marketplace plugins: **Superpowers** and **Context7**.
2. Restart Cursor so `/opsx-*` commands from OpenSpec load.
3. Read `AGENTS.md`, `docs/PRODUCT.md`, and `docs/superpowers/ROADMAP.md`.
4. Review Stage 1: `openspec/changes/bootstrap-payload-app/`.

Do not add Context7 or Superpowers to `.cursor/mcp.json` if they are already user-level plugins.

## Spec workflow

```text
brainstorm (Superpowers) → /opsx-propose (OpenSpec) → writing-plans → /opsx-apply → review → /opsx-archive
```

Only one OpenSpec change is active at a time. Stage 1: `bootstrap-payload-app`.

## Later (after Stage 1 is approved)

```bash
pnpx create-payload-app@latest -n react-todo -t blank --db sqlite --db-accept-recommended --use-pnpm
```

Admin: `http://localhost:3000/admin` (first visit creates the first user).

## Docs

- Product: `docs/PRODUCT.md`
- Roadmap: `docs/superpowers/ROADMAP.md`
- Stage 1 design: `docs/superpowers/specs/2026-08-29-payload-bootstrap-design.md`
- OpenSpec config: `openspec/config.yaml`
