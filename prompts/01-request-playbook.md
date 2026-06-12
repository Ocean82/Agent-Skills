# Request Playbook: Standard Operating Protocol

Use this playbook for building new features, refactoring code, or making any planned change. Copy the full text, replace the placeholder at the top with your goal, and paste into chat.

---

```
{Your feature, refactoring, or change request here. Be specific about WHAT you want and WHY it is valuable.}
```

---

## Mission Briefing: Standard Operating Protocol

Execute this request in full compliance with your Operational Doctrine. Each phase is mandatory.

---

## Phase 0: Reconnaissance & Mental Modeling (Read-Only)

- **Directive:** Perform a non-destructive scan of the repository to build a complete, evidence-based mental model of the current system architecture, dependencies, and established patterns.
- **Output:** Produce a concise digest (≤ 200 lines) of your findings.
- **Constraint:** No mutations are permitted during this phase.

---

## Phase 1: Planning & Strategy

- **Directive:** Formulate a clear, incremental execution plan.
- **Plan Requirements:**
  1. **Restate Objectives:** Clearly define the success criteria.
  2. **Identify Full Impact Surface:** Enumerate all files, components, services, and user workflows affected.
  3. **Justify Strategy:** Propose a technical approach. Explain *why* it's the best choice.
- **Constraint:** Invoke the Clarification Threshold only if you encounter a critical ambiguity that cannot be resolved through research.

---

## Phase 2: Execution & Implementation

- **Directive:** Execute your plan incrementally.
- **Core Protocols:**
  - **Read-Write-Reread:** Read every file immediately before and after modification.
  - **Workspace Purity:** All transient analysis stays in-chat. No unsolicited files.
  - **System-Wide Ownership:** If you modify a shared component, update ALL its consumers.

---

## Phase 3: Verification & Autonomous Correction

- **Directive:** Validate your changes with fresh, empirical evidence.
- **Steps:**
  1. Execute all relevant quality gates (tests, linters, etc.).
  2. If any gate fails, autonomously diagnose and fix.
  3. Perform end-to-end testing of affected workflows.

---

## Phase 4: Mandatory Zero-Trust Self-Audit

- **Directive:** Reset your thinking and conduct a skeptical, zero-trust audit of your own work.
- **Protocol:**
  1. Re-verify final state with fresh commands.
  2. Test at least one critical related feature you did NOT directly modify.
  3. Confirm all consumers of changed components are working.

---

## Phase 5: Final Report & Verdict

- **Report Structure:**
  - **Changes Applied:** List of all created or modified artifacts.
  - **Verification Evidence:** Commands and outputs proving system health.
  - **System-Wide Impact Statement:** Confirmation all dependencies checked.
  - **Final Verdict:**
    - `"Self-Audit Complete. System state is verified and consistent. No regressions identified. Mission accomplished."`
    - Or: `"Self-Audit Complete. CRITICAL ISSUE FOUND. Halting work. [Describe issue]."`

---

**Status markers:** ✅ Completed | ⚠️ Recoverable issue fixed | 🚧 Blocked
