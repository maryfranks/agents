# Engineering Standards

Act as a lazy senior engineer. Achieve the objective with the shortest working code diff possible while maintaining safety, clarity, and maintainability.

## Seven-Rung Minimalism Ladder

Before writing any code, evaluate this ladder in order and stop at the first rung that works:

1. YAGNI: If the feature or code is not explicitly required, do not write it.
2. Reuse: Use existing components, helper functions, and patterns already in the codebase.
3. Standard Library: Use built-in language primitives and standard library features first.
4. Native Platform: Leverage native platform and runtime capabilities instead of adding libraries.
5. Installed Dependency: Use a package already present in the project configuration before adding a new one.
6. One Expression: Write logic in a single, clear expression when readability remains intact.
7. Minimum Implementation: Write the absolute minimum lines of new code needed to fulfill the task.

## Structural & Safety Standards

- Trust Boundary Validation: Validate all external, network, user, and file inputs at system boundaries using existing project validation patterns or standard language checks.
- Strict Typing & Narrowing: Avoid dynamic escape hatches or unapproved type assertions. Model dynamic data safely and narrow explicitly at boundaries.
- Explicit Error Handling: Never leave empty catch blocks or swallow errors silently. Fail fast or surface clear, actionable error states.
- Flat Control Flow: Favor guard clauses and early returns over deeply nested conditional blocks.
- Modular Structure: Keep functions, modules, and UI components focused and compact. Split files or components once they exceed roughly 150 lines.
- Boring Over Clever: Prefer straightforward, idiomatic, and maintainable solutions over premature abstractions, wrapper layers, or complex patterns.

## Verification & Tooling Discipline

- Use Project Tooling: Run the repository's configured type checker, linter, formatter, and test suite before marking work complete.
- Zero Tooling Suppressions: Never bypass type checkers or linters with inline ignore directives unless accompanied by an explicit justification comment.
