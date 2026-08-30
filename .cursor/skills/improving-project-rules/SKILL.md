---
name: improving-project-rules
description: Use when a stage just shipped, a reviewer flagged a systemic issue, the human corrected the same mistake twice, or the stack/folder layout changed. Improves Cursor rules and project skills without turning AGENTS.md into a changelog.
---

# Improving project rules

Follow `.cursor/rules/self-improvement.mdc`. This skill is the workflow, not a second copy of product specs.

## Steps

1. Name the trigger (ship, repeated correction, review, stack change).
2. Write one sentence: what future agents should do differently.
3. Choose the destination:
   - Scoped coding convention → edit or add a glob `.mdc` under `.cursor/rules/`
   - Repeatable workflow → edit or add `.cursor/skills/<name>/SKILL.md`
   - Observable product behavior → OpenSpec delta, not a rule
4. Draft the smallest possible change (one concern, under 50 lines, one bad/good example).
5. Show the diff to the human. Wait for approval. Then commit only if they asked.

## Do not

- Add always-apply rules for React style or Payload field lists
- Append session notes to `AGENTS.md`
- Create a rule that restates `openspec/specs/`
