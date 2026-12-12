---
name: bug-fix
description: Use when fixing a bug, a failing test or a ticket that reports wrong behaviour. Find the root cause, make the smallest fix, prove it with a test.
---

# Bug fix

Work in this order and pause where it says to.

1. **Reproduce.** Read the ticket and the docs it points to (README rules, API contract). Run the existing tests and note which fail. Restate the bug in one or two sentences.
2. **Locate.** Trace the request from entry point to the faulty line (controller → service → repository, or UI → API). Name the file and method. Check nearby code for the same mistake: bugs often come in groups.
3. **Plan, then pause.** Before editing, give a short plan: the cause, the files and methods to change, the tests to add. Wait for the user's go-ahead unless the change is a one-line fix they already asked for.
4. **Fix narrowly.** Change only what the plan names. If you notice another issue, report it in one line and ask before fixing it. Do not reformat or refactor unrelated code.
5. **Tests.** Add a test that fails before the fix and passes after. Cover the edges: boundaries (inclusive/exclusive), empty and null, duplicates, time zones, rounding. Never weaken or delete an existing test to make it pass; if a test seems wrong, say why and ask.
6. **Verify.** Run the full test suite. Report what passed and what failed, with the output.
7. **Summarise.** List the changed files, the root cause and why the fix is correct, in a few lines.

Keep replies short.
