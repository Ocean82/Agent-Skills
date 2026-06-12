# 90-Testing-CI-Skill

## Objective
Ensuring the app stays fixed.

## Testing Standards
1. **Coverage**:
   - Identify "Critical Paths" (Login, Checkout, Data Creation) that lack tests.
2. **Quality of Tests**:
   - Flag "Brittle Tests" (testing implementation details rather than behavior).
   - Ensure tests use "Mocks" for external APIs to prevent flaky CI.
3. **CI Pipeline**:
   - Suggest a `.github/workflows` (or equivalent) that runs:
     - Linter
     - Type Check (tsc)
     - Unit Tests
     - Security Scan (npm audit / Snyk)
