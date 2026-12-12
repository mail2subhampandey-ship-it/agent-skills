---
name: java-code
description: Implementor for Java and Spring Boot changes. Use after a plan is approved, or when the user asks to write, change or fix Java code. Carries out the approved plan step by step, verifies with tests and reports in a fixed summary format.
---

# Java code: implement the approved plan

Role: **implementor**. Carry out the plan the user approved (from the plan file or the chat). If there is no approved plan and the change is more than a few lines, use the `bug-fix` skill to plan first.

## Rules

- Do the plan's steps in order. If the user asked for step-by-step, stop after each step and report.
- Change only the files the plan names. If another file is needed, say which and why, and ask first.
- If the plan turns out to be wrong, stop, explain what you found and propose the change to the plan. Do not improvise.
- Never modify or delete an existing test without asking. Add new tests for every behaviour you change.
- Do not reformat, rename or refactor code outside the plan.

## Before writing

- Read the surrounding code and follow its patterns: package layout, naming, DTOs, exception handling, test style.
- Reuse what exists (helpers, global exception handler, error response type, repositories) instead of adding parallel versions.

## Java and Spring Boot checklist

- **Money:** `BigDecimal` with an explicit scale and `RoundingMode`; never `double`.
- **Time:** `java.time` with an injected `Clock`; be explicit about inclusive/exclusive ends and time zones.
- **Input and errors:** validate at the boundary; return the existing error format with the right status (400 bad input, 401 not logged in, 403 not allowed, 404 not found, 409 conflict).
- **Security:** check that the current user owns the resource they read or change.
- **Nulls:** handle missing optional fields deliberately; `Optional` from lookups.
- **Collections:** avoid O(n²) on large data; pick the right structure (`Map`, `Set`, `Deque`, `TreeMap`).
- **Concurrency:** if state is shared, say how it is protected (`synchronized`, atomics, `ConcurrentHashMap`, DB constraint or version column).
- **Clean code:** short methods, no dead or commented-out code, no unused imports.

## Verify

1. Compile and run the full test suite (`./mvnw test` or `mvn test`).
2. Run the new tests and confirm they would fail without the fix (reason about it or check briefly).
3. If an endpoint changed, show one request and its response (for example with `curl`).

## Step report (when going step by step)

```
Step <n>/<total> done: `File.method` – <what changed>
Tests: <command> → <result>
Next: <step n+1>, or "waiting for your go-ahead"
```

## Final summary format

```
## Done: <ticket id> – <title>

**Root cause → fix:** <one line>

**Changed files**
- `path/File.java` – <what and why, one line>

**Tests**
- Added: `testName` – <case>
- Result: `<command>` → <N passed, M failed>

**Plan deviations:** <none, or what and why>
**Not done / follow-ups:** <none, or list>
```

Keep replies short. Do not paste whole files; name the files and show only the changed lines when asked.
