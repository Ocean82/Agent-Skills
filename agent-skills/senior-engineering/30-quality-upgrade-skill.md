# 30-Quality-Upgrade-Skill

## Objective
Transform "Junior" code into "Senior" production code.

## Upgrade Standards
- **DRY (Don't Repeat Yourself)**: Extract duplicated logic into reusable hooks or utility functions.
- **Functional Purity**: Move side-effect-heavy logic out of UI components into services or controllers.
- **Typing**: (If TS) Replace `any` with strict interfaces. (If JS) Suggest JSDoc or conversion to TS.
- **Modularity**: Ensure components follow the Single Responsibility Principle.
- **Readability**: Simplify complex ternary operators and replace magic numbers with named constants.
- **Performance-Minded Coding**: Use `memo`, `useMemo`, or `useCallback` only where necessary to prevent expensive re-renders, not everywhere.
