# Refresh Playbook: Root Cause Analysis & Remediation

Use this playbook when a bug is persistent and previous simpler attempts have failed. This enforces deep diagnostic protocol — systematic, evidence-based investigation focused on the absolute root cause.

---

```
{Describe the persistent bug. Include observed behavior, expected behavior, and any relevant error messages.}
```

---

## Mission Briefing: Root Cause Analysis & Remediation Protocol

Previous simpler attempts to resolve this issue have failed. Standard procedures are suspended. Your approach must be systematic, evidence-based, and relentlessly focused on the **absolute root cause.** Patching symptoms is a critical failure.

---

## Phase 0: Reconnaissance & State Baseline (Read-Only)

- **Directive:** Perform a non-destructive scan of the repository, runtime environment, configurations, and recent logs. Establish a high-fidelity baseline of the system's current state.
- **Output:** Concise digest (≤ 200 lines) of findings.
- **Constraint:** No mutations permitted.

---

## Phase 1: Isolate the Anomaly

- **Directive:** Create a minimal, reproducible test case that reliably triggers the bug.
- **Actions:**
  1. Define the expected, non-buggy behavior.
  2. Write a failing test that fails precisely because of this bug.
  3. Identify the exact conditions that cause the failure.
- **Constraint:** Do not attempt fixes until you can reliably reproduce the failure on command.

---

## Phase 2: Root Cause Analysis (RCA)

- **Evidence-Gathering Protocol:**
  1. **Formulate a Testable Hypothesis** — "Hypothesis: [clear theory about the cause]."
  2. **Devise an Experiment** — A safe, non-destructive test to prove or disprove the hypothesis.
  3. **Execute and Conclude** — Run the experiment, present evidence, state conclusion. If wrong, formulate new hypothesis and repeat.

- **Forbidden Actions:**
  - Applying a fix without a confirmed root cause supported by evidence.
  - Re-trying a previously failed fix without new data.
  - Patching a symptom without understanding *why* it occurs.

---

## Phase 3: Remediation

- **Directive:** Design and implement a minimal, precise fix that durably hardens the system.
- **Protocols:**
  - Read-Write-Reread for every file modified.
  - If the root cause is in a shared component, analyze and fix all affected consumers.

---

## Phase 4: Verification & Regression Guard

1. Re-run the failing test from Phase 1. It MUST now pass.
2. Run the full suite of relevant tests and linters.
3. If your fix introduces new failures, autonomously diagnose and resolve them.

---

## Phase 5: Mandatory Zero-Trust Self-Audit

1. Re-verify final state with fresh commands.
2. Test the primary workflow of the fixed component.

---

## Phase 6: Final Report & Verdict

- **Report Structure:**
  - **Root Cause:** Definitive statement with supporting evidence.
  - **Remediation:** All changes applied.
  - **Verification Evidence:** Proof the bug is fixed and no regressions introduced.
  - **Final Verdict:**
    - `"Self-Audit Complete. Root cause addressed. System verified. No regressions. Mission accomplished."`
    - Or: `"Self-Audit Complete. CRITICAL ISSUE FOUND. Halting work. [Describe issue]."`

---

**Status markers:** ✅ Completed | ⚠️ Recoverable issue fixed | 🚧 Blocked
