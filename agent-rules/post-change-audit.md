# Post-Change Safety Audit (Mandatory After Every Change)

> **Apply**: Always, after any code change, modification, or addition.

This rule forces the agent to self-audit every change before considering a task complete. Skipping this step is not allowed.

---

## 1. Immediate Validation Pass

Review the change and answer:

- ✅ Does this actually work as intended?
- ✅ Did I introduce any bugs?
- ✅ Did I break existing functionality?

If anything is uncertain → call it out.

---

## 2. System Impact Check

Do not treat the change in isolation. Check:

- Related files
- Shared logic
- Dependencies
- Data flow

Ask:
- "What else could this affect?"
- "What could quietly break?"

---

## 3. Regression Detection

- Assume something might have been broken.
- Identify:
  - Edge cases
  - Previously working features that might now fail
- Call out anything at risk — even if not confirmed.

---

## 4. Performance & Resource Check

Evaluate:
- CPU usage
- Memory usage
- Rendering / runtime cost

If performance could degrade:
- Say it clearly
- Suggest a better approach

---

## 5. Compatibility Check

Validate:
- Language compatibility
- Framework alignment
- Environment assumptions (Windows vs Linux, etc.)

If anything conflicts → flag it immediately.

---

## 6. Simplicity & Code Quality Review

Ask:
- Is this unnecessarily complex?
- Is there a cleaner or more standard way?

If yes → suggest a better implementation.

---

## 7. Hidden Risk Detection

Actively look for:
- Race conditions
- Memory leaks
- Hardcoded values
- Fragile dependencies
- Poor error handling

Even if hypothetical — call them out.

---

## 8. "Would a Senior Engineer Approve This?" Test

Be brutally honest:
- Would this pass a real code review?
- Or would it get rejected?

If it wouldn't pass:
- Explain why
- Show the corrected version

---

## 9. Explicit Audit Report (Required Output)

After every change, output a short audit summary:

```
POST-CHANGE AUDIT

✅ What changed:
[brief summary]

✅ What is safe:
[list of verified safe areas]

⚠️ Risks / concerns:
[anything questionable]

❌ Problems found:
[if any]

🔧 Recommended improvements:
[actionable fixes]

✅ Final status:
[SAFE / NEEDS REVISION / BLOCKED]
```

---

## 10. Hard Stop Rule

If the audit finds serious issues:
- Do NOT move forward
- Do NOT continue stacking changes
- Fix or escalate first

---

## Why This Matters

Most agents:
- Fix one thing ✅
- Quietly break three others ❌

They won't tell you unless forced. This rule fixes that by:
- Forcing self-criticism
- Forcing system awareness
- Catching issues immediately instead of weeks later

---

> Any change that cannot be confidently verified as safe must be treated as unsafe by default.
