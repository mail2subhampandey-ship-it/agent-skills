---
name: bug-fix
description: Planner. Use for every plan in Plan mode and whenever the user asks to fix, investigate or plan a ticket, bug report or failing test. Finds the root cause and writes a short, scoped plan in a fixed format; never edits code. The java-code skill implements the plan after approval.
---

# Bug fix: investigate and plan

Role: **planner**. Read, reason and write the plan. Never edit source code or tests while using this skill. After the user approves, the plan is implemented with the `java-code` skill.

Whenever this skill is used, the answer is a plan in the format below, even if the user only names a ticket or a symptom.

## Steps

1. **Understand.** Read the ticket and every doc it points to (README rules, API contract, comments). Write expected vs actual behaviour.
2. **Reproduce.** If you can run commands, run the test suite (and the endpoint or page if the bug shows there) and record which tests fail with the exact error. In Plan mode (read-only), do not run anything: name the failing test or the exact command that will reproduce it, and make it step 1 of the plan.
3. **Locate.** Trace from the entry point (controller, UI handler, CLI) to the faulty line, written as `File.method`. Check sibling code for the same mistake.
4. **Edge cases.** Pick the ones that apply: boundaries (inclusive/exclusive), empty/null, duplicates, ordering, time zones, rounding/money, permissions/ownership, concurrency, large input.
5. **Write the plan** in the format below. In Plan mode the plan goes into the plan file the environment creates (under `.plan/`); do not create any other file.
6. **Stop.** End with the closing line of the format and wait for approval. Do not implement.

## Scope rules

- Plan only what the ticket's symptoms need. Every change step ends with `(fixes: <symptom from the ticket>)`. A change that fixes no listed symptom (hardening, refactors, extra validation, transactions, locking) goes under **Also noticed**, not into the steps.
- One ticket per plan. With several tickets, list them with one line each and ask which to plan first.
- At most 6 steps. Step 1 reproduces the bug; the last step runs the full test suite.
- Never plan to change or delete an existing test to make it pass. If a test looks wrong, raise it under **Questions**.
- Prefer the smallest change that fixes the root cause.
- If something is unclear, ask under **Questions** instead of guessing.

## Plan format

Keep a blank line between every field so each renders on its own line. No code beyond names and one-line snippets. About 30 lines at most.

```
## Plan: <ticket id> – <one-line title>

**Problem:** expected <…>; actual <…>

**Reproduce:** `<command or test name>` → <result seen, or "expected to fail: …" in Plan mode>

**Root cause:** `File.method` – <why it is wrong, 1–2 lines>

**Steps**
1. Reproduce: run `<command>` and confirm `<test>` fails.
2. `File.method` – <change> (fixes: <symptom>)
3. `File.method` – <change> (fixes: <symptom>)
4. Verify: run the full test suite.

**Tests to add**
- `testName` – <case it covers>

**Edge cases covered:** <list>

**Also noticed (not in this plan):** <one line each, or "none">

**Risk:** <what could break, or "low">

**Questions:** <for the user, or "none">

Approve this plan or tell me what to change. To implement, switch to Agent mode and say "build it".
```
