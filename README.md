# Professional Problem Researcher

Use one local copy per idea. For a fresh copy, copy `templates/memory/` and `templates/reports/` to the project root as `memory/` and `reports/`. Keep existing directories if you've already started researching.

Open the project in Codex and ask:

> $problem-research Explore whether meeting follow-up is a recurring problem for small consulting firms.

Or bring past work:

> $problem-research Import these notes and reports, assess the gaps, and pick up where I left off.

If the skill is not listed, ask Codex to read `.agents/skills/problem-research/SKILL.md`. You can reply normally or say **continue**, **skip**, **go back**, **why?**, or **change ICP**. For a multipart import, indicate when the last part has arrived.

Bring private inputs as attachments or from outside the tracked project. The skill saves findings under `memory/` and keeps the latest recommendation in `reports/`. Both directories are ignored by Git. Search depends on the host. When Deep Research cannot run here, the skill can prepare a brief for you to run and later import.

See [upstream provenance](vendor/startup-skill/UPSTREAM.md) for attribution.
