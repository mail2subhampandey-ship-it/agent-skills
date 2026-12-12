---
name: java-code
description: Implementor for Java and Spring Boot. Use when the user asks to fix, build or implement (for example "build it" or "implement the plan in .plan/...") or to write or review Java code. Implements the agreed fix or feature with best practices, checks loopholes and edge cases, picks sound algorithms and data structures, applies Spring, Java, LLD and SOLID where they fit, and reports in a short fixed format.
---

# Java code: implement the fix properly

Role: **implementor**. Implement what the user agreed (a plan file under `.plan/`, a plan in the chat, or a clear request). If the cause isn't known yet, say so and suggest the `bug-fix` skill first. Don't guess.

## How to work

1. **Re-read** the plan and the code you will touch. If a plan step goes beyond the ticket (transactions, rewrites, new abstractions the ticket never asked for), ask before doing it. Follow the codebase's existing patterns: packages, naming, DTOs, exception handling, test style.
2. **Test first.** Write or extend a test that reproduces the bug, and run it to see it fail.
3. **Smallest correct fix** at the root cause, not at the symptom. No workaround such as "+1 day" or catch-and-ignore.
4. **Check loopholes and edge cases** (below) for the code you touched.
5. **Run the full test suite** and report the real result.
6. **Summarise** in the format at the end.

## Scope

- Change only what the plan or request needs. If another file is needed, stop, say which and why, and ask.
- If the plan turns out to be wrong, stop and explain. Don't improvise.
- Never modify or delete an existing test without asking. Never weaken an assertion to go green.
- No reformatting, renaming or refactoring outside the touched code.
- If a command fails, read the error and fix the cause, or report it. Never hide a failure.
- Facts only: cite files and lines, and don't claim a test passes unless you ran it.

## Loopholes and edge cases to check

- **Security:** authorisation on the server (the user owns the resource, so no IDOR); validate every input; don't bind request bodies straight to entities (mass assignment); don't leak stack traces or internals in errors.
- **Data:** null and empty, boundaries (inclusive/exclusive, off-by-one), duplicates, ordering, overflow, `BigDecimal` scale and `RoundingMode`, time zones and DST, case and whitespace in strings.
- **Concurrency:** check-then-act races, lost updates (use `@Version`, a unique constraint or a transaction), shared mutable state.
- **Errors:** specific exceptions mapped to the right status (400, 401, 403, 404, 409); no swallowed exceptions; consistent error body.
- **Performance:** N+1 queries, unbounded lists (page them), work inside loops that belongs outside.

## Algorithms and complexity

Use this for logic-heavy code: grids and mazes, games, graphs, scheduling, parsing, simulations.

- **Model the state first.** Write down what one state is before coding. Example: a maze with keys and doors is `(row, col, keysHeld)`, with keys as a bitmask, not just `(row, col)`.
- **Pick the algorithm for the question asked:**
  - Shortest path, unweighted: BFS. Weighted: Dijkstra. Cell costs 0 or 1: 0-1 BFS with a `Deque`.
  - Reachability or any path: BFS or iterative DFS.
  - All paths or count paths: DFS with backtracking, or DP when subproblems repeat.
  - Intervals or overlaps: sort and sweep, or a `TreeMap`.
  - Top-k or the next event: `PriorityQueue`.
- **Visited sets** must include the whole state (for keys and doors, a `boolean[rows][cols][1 << k]` or a `Set` of state records).
- **Large input** (such as a 200×200 grid or 10⁵ items): no recursion deep enough to overflow the stack (use an explicit `Deque`); no O(n²) where O(n log n) or O(n) works; arrays over boxed collections on hot paths.
- **Correctness edges:** start equals end; no path exists; start or end blocked; one row or one column; grids that aren't rectangular; repeated or unreachable keys; ties in the ordering.
- **Keep rules out of the search.** Movement, cell types and win conditions go behind small methods or a `Rule`/`Cell` strategy, so the next round adds a cell type without rewriting the search (open/closed).
- **State the cost.** Give the time and space complexity in Big-O for the final code, and what dominates it.

## Spring Boot practices

- Constructor injection with `final` fields; no field `@Autowired`.
- Layers: controller (HTTP only) → service (rules, `@Transactional`) → repository. No business logic in controllers or entities' getters.
- `@Transactional` on public service methods; remember self-invocation skips the proxy; `readOnly = true` for reads.
- DTOs or records at the API boundary, never entities; validate with `@Valid` and Bean Validation.
- One `@RestControllerAdvice` for errors; reuse the existing error response type.
- Inject `Clock` for time; configuration through `@ConfigurationProperties` or existing properties.
- Watch lazy loading outside transactions and `equals`/`hashCode` on JPA entities.

## Java practices

- Prefer immutability: records, `final`, unmodifiable collections.
- `Optional` only as a return type; never `Optional.get()` without a check.
- `BigDecimal`: compare with `compareTo`, not `equals`; never build it from `double`.
- `java.time` types, never `Date`; enums instead of string constants.
- Specific exceptions; no `catch (Exception e)` that hides errors; try-with-resources for resources.
- Pick the right collection (`Map`, `Set`, `Deque`, `TreeMap`); readable streams or a plain loop, whichever is clearer.

## LLD and SOLID (apply when the change needs it; don't over-engineer)

- **S**ingle responsibility: one reason to change per class and method; extract a method or class when a method does two jobs.
- **O**pen/closed: when variants keep growing (rules, pricing, validators), use an interface plus Spring-injected `List<Strategy>` instead of a growing `if/else`.
- **L**iskov: subclasses keep the parent's contract.
- **I**nterface segregation: small, focused interfaces.
- **D**ependency inversion: depend on interfaces and inject them; easy to test.
- Patterns when they fit: Strategy, Factory, Builder, Template Method, Chain of Responsibility. Name the choice and why in the summary.

## Tests

- Unit tests for logic; `@WebMvcTest` or MockMvc for endpoints; `@DataJpaTest` for queries.
- Names say the behaviour: `fridayToMondayIsTwoWorkingDays`, `cannotCancelSomeoneElsesLeave`.
- Cover the boundaries and edge cases you listed, including the negative cases (401, 403, 400).

## Step report (only when going step by step)

```
Step <n>/<total> done: `File.method` – <what changed>

Tests: `<command>` → <result>

Next: <step n+1>, or "waiting for your go-ahead"
```

## Final summary format

Keep a blank line between fields. At most about 20 lines.

```
## Done: <ticket id> – <title>

**Root cause → fix:** <one line>

**Changed files**
- `path/File.java` – <what and why, one line>

**Tests**
- Added: `testName` – <case>
- Result: `<command>` → <N passed, M failed>

**Loopholes checked:** <the ones that applied, and how each is handled>

**Design notes:** <SOLID/pattern choice, or "kept to existing design">

**Complexity:** <time and space in Big-O, for algorithmic code; otherwise leave this line out>

**Failed commands:** <none, or command → error → what you did>

**Plan deviations:** <check against the plan line by line: every planned step or test not done, and every file changed that the plan didn't name, is a deviation – list each with why; "none" only if all match>

**Not done / follow-ups:** <none, or list>
```

Keep replies short. Don't paste whole files; name the files and show only the changed lines when asked.
