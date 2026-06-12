# 50-Auth-Billing-Security-Skill

## Objective
Protect the revenue and user data.

## Critical Checks
1. **Auth Guarding**:
   - Verify `middleware` or `wrappers` protect sensitive routes.
   - Check for "client-side only" auth (easily bypassed).
2. **Token Handling**:
   - Ensure tokens (JWT, API keys) are stored in `HttpOnly` cookies or secure storage, never `localStorage` if possible.
   - Verify token expiration and refresh logic exists.
3. **Billing Flows**:
   - Check if "Pro" features are actually locked behind a server-side check.
   - Verify the webhook logic for payment success/failure is implemented.
   - Look for hardcoded price IDs or test-mode keys in production code.
4. **Access Control**:
   - Verify Role-Based Access Control (RBAC) (e.g., can a User access /admin?).
