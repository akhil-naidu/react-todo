# react-todo

Demo todo app. This session (Grok 4.6) is the **decision layer**. Subagents research and implement. Do not scaffold or ship application code until the active OpenSpec change is approved and a Superpowers plan exists.

## Required user plugins

Install in Cursor (they do not travel with git):

- **Superpowers** — brainstorming, writing-plans, subagent-driven-development
- **Context7** — current library docs (`resolve-library-id`, `query-docs`)

Do not copy Superpowers or Context7 into this repo. Do not add them to `.cursor/mcp.json` while they are user-level plugins.

## Where truth lives

| Kind | Path | Owner |
| --- | --- | --- |
| Product behavior (living) | `openspec/specs/` | OpenSpec after archive |
| Proposed change | `openspec/changes/<id>/` | OpenSpec propose |
| Design notes | `docs/superpowers/specs/` | Superpowers brainstorming |
| Implementation plan | `docs/superpowers/plans/` | Superpowers writing-plans |
| Stage map | `docs/superpowers/ROADMAP.md` | Humans + main agent |
| Planning context | `openspec/config.yaml` | OpenSpec |

Read `openspec/config.yaml` before writing OpenSpec artifacts. Read `docs/PRODUCT.md` for the full demo product (later stages).

## Skill routing

1. New capability → Superpowers `brainstorming` → OpenSpec `/opsx-propose` → Superpowers `writing-plans`
2. Execute a plan → Superpowers `subagent-driven-development` (one task, one subagent)
3. Library/API questions → Context7 skill, then `query-docs`
4. After a stage ships → `self-improvement` rule + `openspec-archive-change`

Project skills: `.cursor/skills/`, `.agents/skills/` (frontend-design, vercel-react-best-practices, web-design-guidelines). OpenSpec skills: `.cursor/skills/openspec-*`. Slash commands: `/opsx-propose`, `/opsx-explore`, `/opsx-apply`, `/opsx-update`, `/opsx-sync`, `/opsx-archive`.

## Hard stops

- One OpenSpec change at a time for this demo. Stage 1 is `bootstrap-payload-app` only.
- Main agent does not implement Payload/Next.js source. Dispatch a subagent.
- Before any git commit, follow `.cursor/rules/review-before-commit.mdc`.
- Do not invent MongoDB, payments, OAuth, or a second frontend app in Stage 1.
