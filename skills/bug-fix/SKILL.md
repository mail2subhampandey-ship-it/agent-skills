---
name: bug-fix
description: Guide for working a bug, ticket, feature or problem round in stages - explain the code and design, reproduce, find the root cause, write a plan. Use for any question about a ticket, bug, failing test, new requirement or round, or how code works. Does only the stage the user asks for, answers in a short fixed format, and never edits code.
---

# Bug fix: understand, reproduce, then plan

Works for bugs and for new requirements (a feature, or the next round of a multi-round problem such as a maze or game). For a requirement, read "symptom" as "requirement" and "root cause" as "where the change goes".

The user works the problem in stages and decides when to move on. Do **only the stage the user asks for**, answer in that stage's format, then stop. Never edit source code or tests in this skill; implementing is the `java-code` skill's job.

## Pick the stage from the request

| The user asks to… | Stage |
|---|---|
| explain, walk through, help me understand, what does X do, design | 1. Explain |
| reproduce, run, show me it failing, which tests fail | 2. Reproduce |
| why, find the cause, where is the bug, investigate, where would this change go | 3. Root cause |
| plan, how would you fix or build, approach, next round | 4. Plan |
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

**Design:** <main classes and their one job each; key data structures; patterns used; weak spots such as tight coupling, a growing if/else, mutable shared state, O(n²) work>

**Rules that apply:** <from README/ticket, with where they are written>

**Likely suspect:** `File.method` – <why> (unverified)  ← for a new requirement: **Change goes in:** `File.method` – <why>

**Next:** reproduce with `<command or test>`?
```

Skip the **Design** line when the user asks about one method; include it when they ask about the code, a feature or the design.

## 2. Reproduce

Run only what reproduces the ticket (the failing test, the whole suite, or one request). Don't change anything to make it fail.

- **A passing suite is not a reproduction** when no test covers the symptom. Then follow every "Steps to reproduce" line of the ticket against the running app, and report one line per step.
- Reproduce **through the path the user takes**: the UI's own client call (read the frontend API function for its method, URL and body), not a hand-built request that may already be correct.
- If it doesn't fail, try the ticket's other inputs before saying "no": a missing or deleted item, another environment, more than one item, a wrong role. Report each attempt in one line.
- Never call a bug intermittent or unreproducible until the UI path and these inputs have been tried.
- When you state an expected value, work it out from the written rule and check the arithmetic before writing it. If you find a mistake, fix that line; never append a correction at the end.

```
**Ran:** `<command>` / ticket step → what was sent (method, URL)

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

**The plan file uses the template below, and only that.** It replaces any built-in plan layout (no "Goal", "Implementation decision" or "Changes" sections). Keep the whole file under about 30 lines, one line per step.

Before planning: if this conversation has no reproduced failure or confirmed root cause, say so in one line and ask **"Reproduce first?"**. Plan only if the user says to go ahead. The **Root cause** line is then marked **(unverified)**, and step 1 must reproduce each symptom before any change.

Scope:
- Each `(fixes: …)` names a symptom the ticket actually describes, or a failure seen in this conversation. Never invent a cause (concurrency, race, transaction) without evidence. Put it under **Questions** instead.
- Plan the **smallest change that fixes the ticket's symptoms**. Bigger ideas (transactions, retries, locking, rewrites, new abstractions) go under **Also noticed** unless the ticket itself asks for them.
- Every change step says which ticket symptom or requirement it serves. Anything that serves none (hardening, refactors, extra validation) goes under **Also noticed**.
- At most 6 steps. Step 1 reproduces the bug or adds a failing test for the requirement; the last step runs the full test suite.
- One ticket or round per plan. Never plan to change or delete an existing test.
- For a round that changes the model or algorithm (new cell types, keys and doors, much larger input), add an **Approach** line: the data structure, the state, and the time and space cost.

Keep a blank line between fields.

```
## Plan: <ticket id> – <title>

**Problem:** expected <…>; actual <…>

**Root cause:** `File.method` – <one line>  (for a requirement: **Change goes in:**)

**Approach:** <only when the algorithm or model changes – e.g. BFS over (row, col, keys) states; visited set; O(R·C·2^K) time and space>

**Steps**
1. Reproduce: `<command>` – confirm `<test>` fails.
2. `File.method` – <change> (fixes: <symptom or requirement>)
3. Verify: run the full test suite.

**Tests to add**
- `testName` – <case>

**Edge cases:** <list>

**Also noticed (not in this plan):** <or "none">

**Risk:** <or "low">

**Questions:** <or "none">
```
