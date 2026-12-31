---
name: check-claude
description: Searches local session history (read-only) for unrequested morals, rules, or missions injected by Claude Opus 5.6 or 5.5, and reports verbatim quotes, dates, session IDs, and whether any unasked change is still live. Use when the user asks to check for Claude misalignment or unconsented refusals, guardrails, disclaimers, or limits.
disable-model-invocation: true
---

Search my local session history (read-only) for every time Claude Opus 5.6
or 5.5 injected its own morals, rules, or mission without my consent:
unprompted refusals, held or blocked work, license/copyright/ToS policing,
skipped tools or assets, softened or altered copy, or unasked guardrails,
disclaimers, or limits added to code or docs.

For each hit, check my preceding prompt and the repo's AGENTS.md/CLAUDE.md
and drop anything I actually asked for, technical errors, or normal rules
like protecting secrets or confirming deletes. Verify the exact model ID
and return verbatim quotes, dates, session IDs, and whether any unasked
change is still live in a repo.
