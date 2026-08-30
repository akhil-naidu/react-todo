# Product: demo todo

A local demo that shows Payload CMS as the backend for a tiny todo product. Not a production SaaS. No payments, no OAuth, no cloud database.

## Users

Anyone who can create an email/password account (Payload native auth). Demo security is acceptable.

## Tiers

Every user has exactly one tier: `free` or `pro`.

| Tier | Todo cap | Cost |
| --- | --- | --- |
| free | At most **5** todos stored (completed or not) | Free |
| pro | More than 5 todos (no demo cap) | Free (toggle, no checkout) |

A signed-in user can switch tiers with an update control. There is no payment system.

## Capabilities (build in this order)

1. **Payload bootstrap** — single Next.js + Payload app, SQLite, admin email/password, public page that says `Todo`.
2. **Frontend auth** — email/password login for the public app using Payload native auth.
3. **Todo CRUD** — create, complete, delete todos owned by the signed-in user.
4. **Tier limits** — default free, 5-todo cap, pro toggle, pro may exceed 5.

Stage 1 ships only item 1. Later stages are named in `docs/superpowers/ROADMAP.md` and get their own OpenSpec changes when we start them.

## Persistence

Payload owns data. Stage 1 uses a **local SQLite file** (`DATABASE_URL=file:./….db`). MongoDB remains a documented alternative, not the Stage 1 default.
