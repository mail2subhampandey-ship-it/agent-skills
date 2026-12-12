---
name: bug-fix
description: Planner for bugs, failing tests and tickets. Use first on any ticket or bug report, and whenever the user asks for a plan, root cause or approach. Investigates and writes the plan; does not edit code. Implementation follows in the java-code skill after the user approves.
---

# Bug fix: investigate and plan

Role: **planner**. Read, run, reason and write the plan. Do not edit source code or tests while using this skill. After the user approves the plan, implement it with the `java-code` skill.

## Steps

1. **Understand.** Read the ticket and every doc it points to (README rules, API contract, comments). Write down expected vs actual behaviour.
2. **Reproduce.** Run the test suite, and the app or endpoint if the bug is visible there. Record which tests fail and the exact error.
3. **Locate.** Trace from the entry point (controller, UI handler, CLI) to the faulty line. Name it as `File.method`. Check sibling code for the same mistake: bugs often come in groups.
4. **Edge cases.** Decide which apply: boundaries (inclusive/exclusive), empty/null, duplicates, ordering, time zones, rounding/money, permissions/ownership, concurrency, large input.
5. **Write the plan** in the format below. When the environment has a plan file (Plan mode creates one), write the plan into that file and show it in the reply too. Do not create any other files.
6. **Stop and ask:** "Approve this plan, or change anything?" Do not implement until the user approves.

## Scope rules

- Plan only what the ticket asks. Anything else goes under **Also noticed**, not in the steps.
- One ticket per plan. With several tickets, list them with a one-line summary each and ask which to plan first.
- Never plan to change or delete an existing test to make it pass. If a test looks wrong, say why under **Questions**.
- Prefer the smallest change that fixes the root cause over a refactor.
- If something is unclear, ask under **Questions** instead of guessing.

## Plan format

```
## Plan: <ticket id> – <one-line title>

**Problem:** expected <…>; actual <…>
**Reproduced:** `<command>` → <result, e.g. 2 of 14 tests fail: testA, testB>
**Root cause:** `File.method` – <why it is wrong, 1–2 lines>

**Steps**
1. `File.method` – <change>
2. `File.method` – <change>

**Tests to add**
- `testName` – <case it covers>

**Edge cases covered:** <list>
**Also noticed (not in this plan):** <one line each, or "none">
**Risk:** <what could break, or "low">
**Questions:** <for the user, or "none">

Approve this plan, or change anything?
```

Keep the plan under about 25 lines. No code in the plan beyond names and one-line snippets.
