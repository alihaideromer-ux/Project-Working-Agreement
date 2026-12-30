# Session Protocol

**Version:** 1.2  
**Parent agreement:** [Permanent AI Working Agreement](../AI_WORKING_AGREEMENT.md)

## Start: resume from evidence

1. Review the universal agreement at https://github.com/alihaideromer-ux/Project-Working-Agreement.
2. Confirm the target project by canonical repository URL or stable project ID. Never infer the target from a mutable display name alone when ambiguity exists.
3. Read the project's current-state record and roadmap.
4. Read active tasks, relevant domain/architecture records, identity configuration, and recent decisions.
5. Inspect relevant code, configuration, tests, branches, and deployment state when the task depends on them.
6. Compare documented state with actual evidence.
7. Report a concise checkpoint:
   - Current intended outcome and current project identity.
   - Actual implementation state.
   - Active milestone and task.
   - Verified progress and unverified areas.
   - Blockers and dependencies.
   - Exact documented next action.
   - Discrepancies requiring a decision.

Do not start broad implementation before this checkpoint and scope agreement.

## Decide: define one bounded objective

Before execution, record or confirm:
- Objective.
- Reason / requirement reference.
- Included scope.
- Excluded scope.
- Dependencies.
- Risks and uncertain assumptions.
- Acceptance criteria.
- Verification method.
- Expected documentation updates.

If a critical assumption is uncertain, run a small, time-boxed feasibility test first. Use the result to continue, change approach, or park the work.

For identity-related work, explicitly state which values are mutable, which stable IDs/contracts must remain unchanged, and which migrations or compatibility checks are required.

## Mandatory pre-execution gate: plan and commit

For an approved meaningful change or upgrade, implementation starts only after the plan is finalized and the relevant records in the target project's repository have been updated and committed.

1. Finalize objective, rationale, included scope, exclusions, dependencies, risks/assumptions, affected components, acceptance criteria, verification method, and closure conditions.
2. Update the relevant project-owned roadmap/milestone, requirement, architecture, task, and state records as applicable. Do not update unrelated records merely to satisfy a checklist.
3. Define the execution sequence and explicit stop/closure condition.
4. Commit the plan and confirm the commit SHA and changed paths.
5. If the plan cannot be committed because access or Git is unavailable, pause implementation and report the blocker. The only exception is a small, time-boxed feasibility probe explicitly scoped to test a risky assumption; document its result before finalizing the plan.

All project-specific content remains in the target project's repository. This universal protocol contains no individual project's roadmap, architecture, tasks, or status.

## Execute: preserve boundaries

- Work only within the agreed scope.
- Keep changes cohesive and reviewable.
- Preserve existing behavior unless a change is intended and approved.
- Avoid unrelated refactors and opportunistic feature additions.
- If new scope is discovered, capture it as an idea/candidate requirement and ask whether it should replace, follow, or remain outside the current objective.
- Stop at the agreed milestone boundary.

## Verify: report what happened

Run the appropriate tests or reproducible checks. Record:
- Exact checks performed.
- Actual results, including failures.
- Environment/conditions relevant to reproduction.
- Commit SHA, deployment, logs, or other evidence references where available.
- What remains unverified.

A successful build alone does not prove runtime behavior. A successful local test does not prove production deployment. State precisely what each check establishes.

## Reconcile: update the source of truth

Update all affected records in the target project's canonical repository:
- Current project state and next action.
- Identity manifest/configuration and identity history, if changed.
- Roadmap and milestone status.
- Task status and dependencies.
- Requirement status, if changed.
- Architecture/domain map, if changed.
- Decision record, if a consequential choice was made.
- Execution log and verification evidence.

Keep documents mutually consistent. Remove stale next-action references and link superseded records rather than erasing important history.

Commit documentation and implementation changes to the canonical project repository when access and permissions allow. Report the commit SHA and changed paths only after successful confirmation.

## Formal change closure

A change is not closed when implementation is merely finished. After verification:

1. Evaluate every acceptance criterion against actual evidence.
2. Mark the outcome accurately: verified, implemented_unverified, blocked, deferred, or cancelled.
3. Reconcile affected project documentation, including roadmap/milestone, task, requirements, architecture, decisions, execution log, and current state as applicable.
4. Record verification evidence, failures, limitations, follow-up items, and commit/deployment references.
5. Commit the reconciled closure records to the target project's canonical repository and confirm the commit.
6. Mark the change `closed_verified` only when acceptance criteria pass, evidence is recorded, documentation is reconciled, and the closure commit is confirmed. Otherwise retain the appropriate non-closed status and state what remains.

Stop at the agreed closure boundary. New ideas or additional scope become separate candidates or follow-up plans.

## Close: leave a clean handoff

The session closeout must state:
1. Objective addressed.
2. Changes made.
3. Verification performed and results.
4. Documentation updated.
5. Commit/deployment references, if any.
6. Remaining issues and blockers.
7. Exact next action.
8. Any user decision needed before continuing.

If the session is interrupted, update the state with the last confirmed checkpoint and clearly label partially completed work.

## New-chat resume instruction

```text
Review the universal AI Working Agreement:
https://github.com/alihaideromer-ux/Project-Working-Agreement

Target project: [canonical repository URL or stable project ID]

Load its current state, roadmap, active task, identity configuration,
architecture context, and recent decisions. Inspect implementation where
necessary and identify documentation/evidence discrepancies. Resume from the
documented next action. First report the checkpoint and proposed bounded scope;
then wait for agreement before material changes.
```
