# 20-Completeness-Check-Skill

## Objective
Find what the developer "forgot" to finish.

## Detection Rules
1. **Stubs & Placeholders**: Search for `TODO`, `FIXME`, `HACK`, and `XXX` comments.
2. **Partial Logic**:
   - Locate functions that only handle the "Happy Path" (success) but have no logic for failure.
   - Find "Hardcoded Values" that should be environment variables or constants.
3. **Edge Cases**:
   - Check if forms handle empty inputs.
   - Check if lists handle "Empty States" (no data found).
   - Check if API calls handle timeouts/offline status.
4. **Loading States**:
   - Verify every async action (button click, page load) has a visual feedback mechanism (spinner, skeleton, disabled state).
