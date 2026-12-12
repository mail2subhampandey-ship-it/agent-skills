# Agent skills

Two skills for AI coding agents that work as a pair:

| Skill | Role | Does |
|---|---|---|
| `skills/bug-fix` | Planner | Reproduce, locate the root cause, list edge cases, write a plan in a fixed format, then stop for approval. No code edits. |
| `skills/java-code` | Implementor | Carry out the approved plan step by step in Java / Spring Boot, add tests, verify, and report in a fixed summary format. |

Flow: ticket → `bug-fix` plan → user approves → `java-code` implements → summary.

Install from GitHub with the URL `https://github.com/mail2subhampandey-ship-it/agent-skills/tree/main/skills`.
