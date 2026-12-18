# Global Agent Instructions

## Memory (`nmem` / Nowledge Mem)
- Before making architectural decisions, non-trivial refactors, or writing/restructuring tests, search Nowledge Mem (`nmem` / `search-memory`) for relevant principles, past decisions, and preferences.
- When a task produces a durable architectural decision, workflow lesson, or principle worth reusing across sessions, suggest distilling it into Nowledge Mem (`distill-memory`).

## Engineering Principles
- **Design**: Prefer orthogonal, clean designs with single mechanisms, clear DDD / Clean Architecture boundaries, and strict lifecycle separation over stateful workarounds.
- **Testing**: Prefer TDD in small iterations. Avoid comments in tests — express intent through self-explanatory test code and naming. Use mutation testing when validating test effectiveness on critical paths.
- **Git**: Commit atomic units of work using Conventional Commits 1.0.0.
