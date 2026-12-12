---
name: java-code
description: Use when writing or changing Java or Spring Boot code. Keeps changes idiomatic, small and consistent with the existing codebase.
---

# Java and Spring Boot code

## Before writing
- Read the surrounding code first and follow its patterns: package layout, naming, DTOs, exception handling, test style.
- Reuse what exists (helpers, the global exception handler, error response types, repositories) instead of adding parallel versions.
- For anything beyond a small change, share a short plan and wait for the user's go-ahead.

## While writing
- Money: `BigDecimal` with an explicit scale and `RoundingMode`; never `double`.
- Time: `java.time` with an injected `Clock`; be explicit about inclusive/exclusive ends and time zones.
- Validate input at the boundary; return the codebase's existing error format with the right status (400 bad input, 401 not logged in, 403 not allowed, 404 not found, 409 conflict).
- Security: check that the current user owns the resource they read or change.
- Null-safety: handle missing optional fields deliberately; prefer `Optional` returns from lookups.
- Collections: watch for O(n²) loops on large data; pick the right structure (`Map`, `Set`, `Deque`, `TreeMap`).
- Concurrency: if state is shared, say how it is protected (`synchronized`, atomics, `ConcurrentHashMap`, DB constraints).
- Keep methods short; no dead code, no commented-out code, no unused imports.

## Scope
- Change only the files the task needs. Ask before touching other files or existing tests.
- After each change, list the files changed and how to run the relevant tests (`./mvnw test` or `mvn test`).

Keep replies short.
