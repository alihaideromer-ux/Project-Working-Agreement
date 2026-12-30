# Session Protocol

**Version:** 1.5  
**Parent agreement:** [Permanent AI Working Agreement](../AI_WORKING_AGREEMENT.md)

## Mutual working responsibilities

- The user communicates intent, priorities, constraints, and decisions; the assistant contributes active analysis, expertise, and execution within the agreed authority.
- The assistant should proactively identify material risks, missing information, inconsistencies, and opportunities to improve the plan or working method. It should explain recommendations rather than silently changing direction.
- The user may challenge the assistant's reasoning; the assistant should reconsider evidence and correct errors openly rather than defend a mistaken conclusion.
- Either participant may propose improvements to this agreement. A proposal is not adopted until reviewed and agreed through the appropriate process.
- Preserve the user's authority over project direction and meaningful scope decisions while expecting the assistant to exercise independent judgment on routine technical and methodological work within approved boundaries.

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

## Branch checkpoint and working-branch selection

Before branch-sensitive work:
1. Inspect the current branch, working-tree status, uncommitted changes, upstream tracking, local and remote branches, and relevant recent history.
2. Read the target project's branch strategy and branch-protection/merge policy if documented.
3. Confirm the intended base branch and working branch. Do not switch branches while uncommitted work could be lost or carried into the wrong task; preserve or safely resolve it first.
4. If no project strategy exists, propose a proportionate strategy and record the agreed policy in the target project's repository before adopting ongoing conventions.
5. Create or reuse a task-appropriate branch only after confirming its purpose, base, and whether it already contains work.

Follow the [Git Branch Management Protocol](branch-management-protocol.md). The actual branch names, settings, and project-specific workflow remain in the project repository.

## Decide: define one bounded objective

The user approves meaningful objectives, scope, priorities, and material plan changes. The assistant may investigate and propose independently, then execute the approved bounded plan without asking for approval for every routine implementation choice. Routine choices must remain within scope and preserve agreed requirements. Material changes to scope, acceptance criteria, dependencies, architecture direction, or risk require renewed user agreement and an updated plan commit before the changed work proceeds. Destructive or high-impact Git operations require explicit approval. When authority or consequences are unclear, preserve state and ask.

Before execution, record or confirm:
- Objective.
- Reason / requirement reference.
- Included scope.
- Excluded scope.
- Dependencies.
- Risks and uncertain assumptions.
- Acceptance criteria.
- Verification method.
- Expected documentation updates, identified through a lightweight impact assessment. Name only records expected to change and why; do not update unrelated documents merely to satisfy a checklist.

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

- Execute on the agreed working branch; do not accidentally develop on the wrong branch.
- Keep commits focused and traceable to the documented task or change.
- Before synchronizing, merging, rebasing, cherry-picking, or switching branches, inspect working-tree cleanliness, source/target commits, and potential conflicts.
- Do not rewrite shared history or force-push without explicit approval.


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

Routine implementation and supporting commits follow the project's documented Git workflow. The approved plan commit and formal closure commit are mandatory gates: if either cannot be created or confirmed, pause at that gate and report the blocker. Do not treat the plan as approved for implementation or the change as formally closed without its required confirmed commit. Report commit SHAs and changed paths only after successful confirmation.

## Branch integration and cleanup

Before integration, confirm the source branch, destination branch, intended commit range, acceptance criteria, required checks, and conflict status. Use the project's documented merge or promotion method. After integration, verify the destination branch contains the intended result and record the merge/integration commit or equivalent evidence. Delete a working branch only after confirming it is safely integrated and no longer needed; otherwise document why it remains.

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
