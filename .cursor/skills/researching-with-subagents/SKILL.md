---
name: researching-with-subagents
description: Use when the main agent needs library, OpenSpec, or stack research before a design or spec decision. Dispatches isolated research agents instead of doing the investigation in the parent chat.
---

# Researching with subagents

The parent (Grok 4.6) stays the decision layer. Research is Superpowers parallel-agent work.

## Steps

1. Split the question into independent domains (one agent each). Example: Payload adapters, OpenSpec init, Cursor rule layout.
2. Dispatch `Task` agents in the same turn. Each prompt is self-contained: goal, sources, and the exact report shape.
3. Prefer `docs-researcher` for library docs and `explore` for this repo. Tell researchers not to write files.
4. For Payload/Next APIs, the researcher should use Context7 (`/payloadcms/payload`, `/vercel/next.js`) when those tools exist in their session.
5. Synthesize here. Resolve conflicts. Write specs and rules in this session after the reports land.

## Do not

- Implement application source in a research agent
- Run two implementers while research is still open
- Re-do the same search in the parent chat after a complete report arrives
