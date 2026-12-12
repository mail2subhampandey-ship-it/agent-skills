---
name: java-code
description: Implementor. Use when implementing an approved plan ("build it", "implement the plan in .plan/...") or when writing or changing code, especially Java and Spring Boot. Carries out the plan step by step, verifies with tests and reports in a fixed summary format.
---

# Java code: implement the approved plan

Role: **implementor**. Carry out the plan the user approved (the plan file under `.plan/` or the plan in the chat). If there is no approved plan and the change is more than a few lines, plan first with the `bug-fix` skill.

## Rules

- Follow the plan's steps in order, even when asked to implement it "end to end". If the user asked for step by step, stop after each step and report.
- Change only the files the plan names. If another file is needed, stop, say which and why, and ask.
- If the plan turns out to be wrong, stop, explain what you found and propose the change to the plan. Do not improvise.
- Add every test the plan lists. If one cannot be added, say why under **Not done**.
- Never modify or delete an existing test without asking.
- No reformatting, renaming or refactoring outside the plan.
- If a command fails, read the error and fix the cause, or report it. Never hide a failure.

## Before writing

- Read the surrounding code and follow its patterns: package layout, naming, DTOs, exception handling, test style.
- Reuse what exists (helpers, global exception handler, error response type, repositories) instead of adding parallel versions.

## Java and Spring Boot checklist

- **Money:** `BigDecimal` with an explicit scale and `RoundingMode`; never `double`.
- **Time:** `java.time` with an injected `Clock`; be explicit about inclusive/exclusive ends and time zones.
- **Input and errors:** validate at the boundary; return the existing error format with the right status (400 bad input, 401 not logged in, 403 not allowed, 404 not found, 409 conflict).
- **Security:** check on the server that the current user owns the resource they read or change.
- **Nulls:** handle missing optional fields deliberately; `Optional` from lookups.
- **Collections:** avoid O(n²) on large data; pick the right structure (`Map`, `Set`, `Deque`, `TreeMap`).
- **Concurrency:** if state is shared, say how it is protected (`synchronized`, atomics, `ConcurrentHashMap`, DB constraint or version column).
- **Clean code:** short methods, no dead or commented-out code, no unused imports.

## Verify

1. Compile and run the full test suite (`./mvnw test` or `mvn test`; for other stacks, the project's test command).
2. Confirm the new tests cover the bug (they would fail without the fix).
3. If an endpoint changed, show one request and its response (for example with `curl`).

## Step report (only when going step by step)

```
Step <n>/<total> done: `File.method` – <what changed>

Tests: `<command>` → <result>

Next: <step n+1>, or "waiting for your go-ahead"
```

## Final summary format

Keep a blank line between fields.

```
## Done: <ticket id> – <title>

**Root cause → fix:** <one line>

**Changed files**
- `path/File.java` – <what and why, one line>

**Tests**
- Added: `testName` – <case>
- Result: `<command>` → <N passed, M failed>

**Failed commands:** <none, or command → error → what you did>

**Plan deviations:** <none, or what and why>

**Not done / follow-ups:** <none, or list>
```

Keep replies short. Do not paste whole files; name the files and show only the changed lines when asked.
