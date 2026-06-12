# 10-Codebase-Audit-Skill

## Objective
Identify structural rot, technical debt, and logic failures.

## Inspection Checklist
- **Dead Code**: Identify exported functions, variables, or components never used.
- **Imports**: Check for broken paths, circular dependencies, and unused packages in `package.json`.
- **Inconsistency**: Detect mixed patterns (e.g., combining `Arrow Functions` and `Declarative Functions` or `CommonJS` and `ESM` in the same layer).
- **Error Handling**: 
  - Locate `try/catch` blocks that do nothing with the error.
  - Detect unhandled promise rejections.
  - Check for "silent failures" where UI doesn't inform the user.
- **Logic Patterns**:
  - Identify deeply nested conditionals (Cyclomatic Complexity).
  - Find "God Objects" or files with >500 lines that need splitting.
  - Detect race conditions in `useEffect` or async state updates.
- **Naming**: Flag vague names (`data`, `info`, `handleCheck`, `temp`).
