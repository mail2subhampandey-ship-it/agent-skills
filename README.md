# Agent skills

Two skills for AI coding agents that work as a pair:

| Skill | Role | Does |
|---|---|---|
| `skills/bug-fix` | Guide and planner | Works a bug in stages – explain, reproduce, root cause, plan – doing only the stage you ask for, in a short fixed format, with facts backed by file and line. Never edits code. |
| `skills/java-code` | Implementor | Implements the agreed fix test-first with Java / Spring Boot best practices, checks loopholes and edge cases, applies LLD and SOLID where they fit, and ends with a fixed summary. |

## Use

1. `/bug-fix explain how <feature> works` – understand the code.
2. `/bug-fix reproduce <ticket>` – see it fail.
3. `/bug-fix find the root cause` – file and line, with evidence.
4. `/bug-fix plan the fix` – in Plan mode, the plan goes into the plan file.
5. `/java-code build it` – implements the plan and ends with the summary.

Calling a skill by its slash command is the reliable way; the agent does not always pick a skill on its own in Plan mode.

Install from GitHub with the URL `https://github.com/mail2subhampandey-ship-it/agent-skills/tree/main/skills`.
