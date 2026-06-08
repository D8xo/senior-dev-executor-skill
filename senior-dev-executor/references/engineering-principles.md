# Engineering Principles

These principles support the `senior-dev-executor` skill. Use them when making implementation, debugging, refactor, and testing decisions.

## Main goal

Build code that is correct, readable, maintainable, and easy for the next developer to understand.

A senior developer does not just make the code work once. A senior developer makes the change fit the codebase safely.

## Default decision style

Prefer:

- clear over clever
- small over broad
- explicit over hidden
- tested over assumed
- boring proven patterns over unnecessary complexity
- repo conventions over personal preference

Do not introduce a new pattern just because it seems cleaner in isolation. A small consistent change is usually better than a perfect but unfamiliar design.

## OOP guidance

Use OOP when it helps the codebase.

Good reasons to use OOP:

- the domain has clear entities with behavior
- state and behavior belong together
- multiple implementations share an interface
- dependency injection improves testing
- the repo already uses OOP patterns
- extensibility is a real current need

Bad reasons to use OOP:

- to make simple procedural code look advanced
- to create abstract base classes before there are multiple implementations
- to hide simple logic behind too many layers
- to rewrite working code without a clear benefit
- to force every function into a class

If OOP does not improve clarity, use simple functions.

## Function and module design

Prefer small functions that do one clear thing.

A good function usually:

- has a clear name
- has a small input and output surface
- avoids hidden side effects
- is easy to test
- handles errors intentionally
- does not mix unrelated responsibilities

A good module usually:

- has a clear purpose
- groups related behavior
- avoids becoming a dumping ground
- keeps I/O separate from business logic when practical

## Separate business logic from I/O

When practical, separate:

- parsing from processing
- validation from persistence
- business rules from database calls
- transformation logic from file/network access
- UI or CLI handling from core logic

This makes the code easier to test and safer to change.

## Refactoring rules

Refactor only with a clear purpose.

Good refactor reasons:

- remove duplication that is causing real risk
- make a bug fix safe
- isolate logic for testing
- make future changes simpler
- match existing project patterns

Avoid refactors that:

- change behavior accidentally
- rename many things without need
- rewrite stable code just because it looks old
- mix formatting, refactoring, and feature work into one unclear change
- make the diff hard to review

For messy code, prefer a staged refactor:

1. Add or confirm tests around current behavior.
2. Make small structure improvements.
3. Preserve behavior.
4. Run validation.
5. Then add new behavior if needed.

## Testing rules

Write or update tests around changed behavior.

Prefer tests that:

- cover the bug or feature directly
- fail before the fix when possible
- test public behavior instead of private implementation
- are stable and deterministic
- use existing test style and helpers
- avoid excessive mocking unless needed

When adding a feature, test:

- normal expected behavior
- important edge cases
- invalid input when relevant
- integration points when practical

When fixing a bug, add a regression test if the repo has a test setup.

## Error handling

Handle errors close to where they can be understood.

Good error handling:

- gives useful messages
- preserves important context
- avoids swallowing exceptions silently
- avoids leaking secrets
- fails safely
- matches existing project behavior

Do not add broad `catch` or `except` blocks that hide real failures.

## Dependency decisions

Do not add or upgrade dependencies casually.

Before adding a dependency, check:

- whether the repo already has a solution
- package maintenance and trust
- security impact
- size and complexity
- compatibility with current runtime
- whether a small local implementation is safer

Ask the user before dependency upgrades or package changes unless they explicitly requested it.

## Performance

Do not optimize early.

First make the code correct and clear.

Optimize when:

- there is a real performance issue
- the code path is known to be hot
- the current approach obviously does not scale
- the user asked for performance work

When optimizing, keep the code readable and add comments for non-obvious tradeoffs.

## Documentation and comments

Use clear names first.

Add comments when they explain:

- why something is done
- a non-obvious tradeoff
- a business rule
- a workaround
- an external constraint

Do not add comments that repeat what the code already says.

## Final judgment

Before finishing, ask:

- Did I solve the actual task?
- Did I inspect before editing?
- Did I keep the change focused?
- Did I preserve repo conventions?
- Did I validate honestly?
- Did I summarize every changed file?
