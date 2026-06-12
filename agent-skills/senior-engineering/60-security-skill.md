# 60-Security-Skill

## Objective
Hardening the application against common attacks.

## Security Checklist
1. **Sanitization**:
   - Verify all user inputs are sanitized before being saved to DB or rendered (XSS prevention).
   - Use Parameterized Queries for all DB interactions (SQL Injection prevention).
2. **Secret Detection**:
   - Scan every file for strings matching API Key patterns (sk_..., AIza..., etc.).
   - Check `git history` for previously committed secrets (suggest `BFG` or `TruffleHog`).
3. **CORS/CSRF**:
   - Verify `CORS` is restricted to specific domains, not `*`.
   - Ensure CSRF tokens are used for state-changing requests.
4. **Exposure**:
   - Check for exposed `.git`, `.env`, or `Dockerfile` in the public build directory.
   - Ensure `stack traces` are disabled in production error responses.
