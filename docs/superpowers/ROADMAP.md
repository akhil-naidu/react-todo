# Spec and plan roadmap

Do not implement more than one stage in a session. Each stage is its own OpenSpec change and its own Superpowers design + plan.

| Stage | OpenSpec change-id | Superpowers design | What ships |
| --- | --- | --- | --- |
| 1 | `bootstrap-payload-app` | `docs/superpowers/specs/2026-08-29-payload-bootstrap-design.md` | Payload 3 + SQLite + `/admin` first-user login + public page text `Todo` |
| 2 | `add-frontend-auth` | (create when Stage 1 is archived) | Public email/password using Payload native users |
| 3 | `add-todo-crud` | (create when Stage 2 is archived) | Todos collection + owner-scoped create/read/update/delete |
| 4 | `add-tier-limits` | (create when Stage 3 is archived) | `free` / `pro` field, 5-todo cap, no-payment toggle |

## Rules

- Stage N+1 must not start until Stage N is implemented, reviewed, and archived into `openspec/specs/`.
- Do not pre-create later change folders. They fail `openspec validate` until deltas exist, and they clutter `openspec list`.
- If a later stage needs a stack change (for example Mongo instead of SQLite), write that as its own change. Do not sneak it into Stage 1.

## Stage 1 status

Artifacts exist. Implementation has **not** started. Next: human reviews the OpenSpec change, then Superpowers `writing-plans`, then `/opsx-apply` via subagents.
