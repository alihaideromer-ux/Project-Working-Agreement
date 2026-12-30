# Execution Log

Append one entry per meaningful execution session. Keep entries factual and link relevant commits, tasks, decisions, and evidence.

## YYYY-MM-DD — [Objective / task ID]

- **Session / task reference:**
- **Milestone:**
- **Objective:**
- **Scope agreed:**
- **Work performed:**
- **Files/components changed:**
- **Identity/configuration changes (if any):**
- **Checks performed:**
- **Actual results:**
- **Evidence:** commit SHA, test output, logs, screenshots, deployment URL, reproduction steps
- **Failures / limitations:**
- **Status:** implemented_unverified | verified | blocked | deferred
- **Documentation reconciled:**
- **Decision references:**
- **Next action:**


## Planned change / upgrade lifecycle fields

For a session belonging to a planned change, include these fields in the entry above:

- **Change ID / lifecycle status:**
- **Approved plan reference:**
- **Plan commit SHA (must exist before implementation):**
- **Scope changes discovered:** include decision and updated plan commit, or state none.
- **Acceptance criteria checked:** list each criterion and pass/fail/not tested.
- **Verification evidence and limitations:**
- **Closure readiness:** ready | not_ready
- **Closure documentation reconciled:**
- **Closure commit SHA:**
- **Final status:** closed_verified | implemented_unverified | blocked | deferred | cancelled

Do not use `closed_verified` unless the acceptance criteria passed, evidence is recorded, affected documentation is reconciled, and the closure commit is confirmed.


## Branch activity fields (when applicable)
- **Working branch:**
- **Base branch / starting commit:**
- **Branch purpose / task reference:**
- **Upstream synchronization performed:**
- **Conflicts and resolution:**
- **Checks run on proposed integration result:**
- **Integration destination and method:**
- **Integration commit / evidence:**
- **Branch cleanup or retention:**
