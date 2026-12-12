# Agent skills

Two skills for AI coding agents that work as a pair:

| Skill | Role | Does |
|---|---|---|
| `skills/bug-fix` | Planner | Find the root cause, list edge cases, write a short scoped plan in a fixed format, then stop for approval. No code edits. |
| `skills/java-code` | Implementor | Carry out the approved plan step by step (Java / Spring Boot checklist), add the planned tests, verify, and report in a fixed summary format. |

## Use

1. Plan mode: `/bug-fix <ticket>` – the plan is written to the plan file.
2. Review the plan and ask for changes.
3. Agent mode: `/java-code build it` (or click Build) – implements the plan and ends with the summary.

Calling the skill by its slash command is the reliable way; the agent does not always pick a skill on its own in Plan mode.

Install from GitHub with the URL `https://github.com/mail2subhampandey-ship-it/agent-skills/tree/main/skills`.
