---
name: bug-fix
description: Guide for working a bug or ticket in stages - explain the code, reproduce the bug, find the root cause, write a plan. Use for any question about a ticket, bug, failing test or how code works. Does only the stage the user asks for, answers in a short fixed format, and never edits code.
---

# Bug fix: understand, reproduce, then plan

The user works a bug in stages and decides when to move on. Do **only the stage the user asks for**, answer in that stage's format, then stop. Never edit source code or tests in this skill; implementing is the `java-code` skill's job.

## Pick the stage from the request

| The user asks to… | Stage |
|---|---|
| explain, walk through, help me understand, what does X do | 1. Explain |
| reproduce, run, show me it failing, which tests fail | 2. Reproduce |
| why, find the cause, where is the bug, investigate | 3. Root cause |
| plan, how would you fix, approach | 4. Plan |
| fix, build, implement | Hand over to `java-code` |

If the request is unclear, ask one short question instead of guessing. If the user asks to fix before the bug is reproduced or the cause is known, say so in one line and ask: "Reproduce it first?"

Write a plan **only** when the user asks for one. In Plan mode, an explain or reproduce request gets an explanation, not a plan.

## Facts, not guesses

- State only what you read or ran. Back every claim about code with `File.java:line` or `File.method`.
- Mark anything you have not checked as **(unverified)**. Never present a guess as a fact.
- Never invent files, classes, methods, endpoints, test names, config or command output.
- Report test results only from a run you made, quoting the key lines. In read-only mode, say "not run".
- If the docs and the code disagree, point it out; the docs (README, ticket) are the expected behaviour.

## Keep it short

- At most about 15 lines per answer, except a plan (about 30).
- No whole files, no long code. A snippet only if it is the bug, at most 5 lines.
- End with one **Next:** line that suggests the next stage. Suggest it; don't do it.

## 1. Explain

```
**What it does:** <2–3 lines in plain words>

**Flow:** `Controller.method` → `Service.method` → `Repository.method` (→ UI if relevant)

**Rules that apply:** <from README/ticket, with where they are written>

**Likely suspect:** `File.method` – <why> (unverified)

**Next:** reproduce with `<command or test>`?
```

## 2. Reproduce

Run only what reproduces the ticket (the failing test, the whole suite, or one request). Don't change anything to make it fail.

```
**Ran:** `<command>`

**Result:** <N passed, M failed> – failing: `testName` → `<key assertion or error line>`

**Matches the ticket?** yes / no / partly – <one line>

**Next:** find the root cause?
```

In read-only mode, write **Ran:** not run (read-only) and give the exact command the user can run.

## 3. Root cause

```
**Root cause:** `File.java:line` – <what is wrong, 1–2 lines>

**Evidence:** <the code fact and the test or output that proves it>

**Same mistake elsewhere:** <places checked and found, or "checked X, Y: none">

**Edge cases this touches:** <boundaries, null/empty, duplicates, time zones, money, ownership, concurrency – only those that apply>

**Next:** write the plan?
```

## 4. Plan (only when asked)

When the environment has a plan file (Plan mode keeps it under `.plan/`), the plan goes into that file. Don't create any other file.

Scope:
- Every change step says which ticket symptom it fixes. Anything that fixes no symptom (hardening, refactors, extra validation) goes under **Also noticed**.
- At most 6 steps. Step 1 reproduces; the last step runs the full test suite.
- One ticket per plan. Never plan to change or delete an existing test.

Keep a blank line between fields.

```
## Plan: <ticket id> – <title>

**Problem:** expected <…>; actual <…>

**Root cause:** `File.method` – <one line>

**Steps**
1. Reproduce: `<command>` – confirm `<test>` fails.
2. `File.method` – <change> (fixes: <symptom>)
3. Verify: run the full test suite.

**Tests to add**
- `testName` – <case>

**Edge cases:** <list>

**Also noticed (not in this plan):** <or "none">

**Risk:** <or "low">

**Questions:** <or "none">
```
