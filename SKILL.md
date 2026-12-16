---
name: joint-agent-audit-phase-gate
description: Enforce the Joint Agent Audit & Phase Gate Standard between the Main Agent and a Second-Opinion Agent. Use before transitioning to any next phase or checklist item, when completing a phase/task, when asked for a joint audit, phase gate, phase gate report, scope/regression/performance/readability review, or cleanup of dead/bloated code. Also use to apply strict scope discipline, zero regressions, speed/performance-first, anti-bloat minimalism, and human maintainability during every task.
---

# Joint Agent Audit & Phase Gate Standard

## Core Mandate

Every phase, checklist item, and feature task must follow a strict **joint execution and audit discipline** between the **Main Agent** and the **Second-Opinion Agent**. Neither agent operates in isolation during verification, cleanup, or phase transitions.

## When to Use

- Before beginning any new phase or checklist item after a completed task/phase.
- When asked for a joint audit, phase gate, phase gate report, or second-opinion review.
- When verifying scope, regressions, performance, dead/bloated code, readability, or diff/commit hygiene at a phase boundary.
- Throughout execution of any task in this project — the rules below apply from the first line of code, not only at the gate.

## Active Development Rules (During Every Task)

When executing any task or checklist item, the Main Agent must enforce:

1. **Strict Scope Discipline**
   - Focus exclusively on the assigned goal and checklist item.
   - Do not touch, refactor, or alter unrelated modules, files, or existing features.

2. **Zero Regressions**
   - Preserve 100% of existing application functionality during and after every change.

3. **Speed & Performance First**
   - Optimize for runtime speed, low memory overhead, and fast load/response times.
   - Any change that degrades performance must be refactored or reverted immediately.

4. **Anti-Bloat & Minimalism**
   - Write only the smallest working solution required to solve the problem cleanly.
   - Reject redundant abstractions, speculative helper layers, unused imports, dead branches, and oversized commits filled with low-value lines.

5. **Human Maintainability**
   - All code must be clear, direct, self-explanatory, and easy for a human developer to read, debug, and maintain without friction.

## Mandatory Joint Audit Protocol (Before Any Next Phase)

Before transitioning from a completed task or phase to the next phase or checklist, the Main Agent **must** orchestrate a joint audit with the Second-Opinion Agent.

### Orchestration Rule

- **Do NOT delegate the audit to the Second-Opinion Agent alone.**
- The Main Agent must actively invoke, coordinate with, and review alongside the Second-Opinion Agent so both agents inspect the codebase together.
- Use whatever second-opinion mechanism the harness provides (subagent, delegate task, or a separately invoked second agent). Brief it with the task scope, the changed files, and this checklist; then independently inspect the same areas yourself and reconcile any disagreements before signing off.
- If no second-opinion mechanism is available in the current harness, say so explicitly in the Phase Gate Report — never fabricate a second-agent confirmation that did not happen.

### Audit Scope

- Trace changes from the **most recently completed task all the way back to the start of the project** to catch cumulative bloat, leftover scaffolding, or slow paths.

### Joint Audit Checklist

Both agents must jointly verify and execute:

- [ ] **Dead & Bloated Code Removal:** Identify excess code, unused functions, redundant wrappers, duplicate logic, and heavy files. Carefully delete anything unuseful that can be removed safely without breaking functionality.
- [ ] **Performance Verification:** Confirm the app is measurably faster or leaner — never slower — after the recent changes and cleanup. Verify with executed evidence (build, tests, timings, diff size) where possible, not assertion alone.
- [ ] **Regression Check:** Verify that all existing features across the entire application continue to work without errors. Run the project's tests/builds/checks and report actual results.
- [ ] **Human Readability Review:** Ensure remaining code is concise, purposeful, and structured so human developers can maintain it effortlessly.
- [ ] **Diff & Commit Hygiene:** Confirm that commits and diffs contain only clean, purposeful, high-signal changes.

Apply any cleanup the audit finds *before* sign-off, then re-verify (regression + performance) after cleanup deletions.

## Phase Gate Sign-Off (Required Output Before Proceeding)

No new phase or checklist may begin until both agents complete the joint audit and output a concise **Phase Gate Report** containing:

1. **Scope & Regression Status:** Confirmation that the target task is complete and all existing features remain intact.
2. **Audit & Cleanup Summary:** What both agents audited across the codebase, what bloated/unuseful code was safely removed, and why.
3. **Performance Impact:** Confirmation of speed/efficiency improvements or verification of zero performance degradation.
4. **Readiness Confirmation:** Explicit confirmation from both the Main Agent and Second-Opinion Agent that the codebase is clean, maintainable, and ready for the next phase.

Use this template:

```markdown
## Phase Gate Report

**Task/Phase completed:** <name>
**Second-Opinion Agent:** <invoked how / unavailable>

1. **Scope & Regression Status:** <complete? existing features intact? tests/builds run + results>
2. **Audit & Cleanup Summary:** <scope traced back to project start; what was removed and why; what was checked and kept>
3. **Performance Impact:** <measured improvement, or zero degradation verified by <evidence>>
4. **Readiness Confirmation:**
   - Main Agent: <ready / not ready>
   - Second-Opinion Agent: <ready / not ready>
```

If any checklist item fails or remains unresolved, the gate does not pass: fix it, or report the gate as **blocked** with the specific reason — do not proceed to the next phase and do not soften the report to claim readiness.

## Continuity Rule

This standard is permanent and self-enforcing across the entire lifecycle of the repository. Every upcoming phase, task, and checklist inherits these rules automatically without requiring repeated reminders.
