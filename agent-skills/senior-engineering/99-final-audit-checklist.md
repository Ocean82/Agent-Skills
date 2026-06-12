# 99-Final-Audit-Checklist

## Step-by-Step Execution
1. [ ] **Scan Environment**: `.env`, `.gitignore`, Dockerfiles.
2. [ ] **Dependency Audit**: `package.json`, outdated libs, unused deps.
3. [ ] **Logic Pass**: Audit all `/api` or `/server` routes for auth/security.
4. [ ] **UI Pass**: Check main user flows for loading/error states.
5. [ ] **Performance Pass**: Check for obvious "big wins" (loops, re-renders).
6. [ ] **Generate Report**: Summarize all findings into `FINDINGS_REPORT.md`.
7. [ ] **Prioritize**: Sort by CRITICAL -> LOW.
8. [ ] **Auto-Fix**: Execute trivial fixes.
9. [ ] **Consult**: Present major changes to the developer for approval.
