# Git Branch Management Protocol

**Status:** Universal procedure  
**Parent agreement:** [Permanent AI Working Agreement](../AI_WORKING_AGREEMENT.md)

## 1. Purpose and boundary

This protocol defines how to reason about and safely manage Git branches across projects. It does not prescribe one branching model for every project.

Each project owns its actual branch strategy, branch names, default branch, protected branches, merge rules, release process, remote configuration, and deployment mappings in its own canonical repository. Use the [Git Branch Strategy Template](templates/git-branch-strategy.md) or an equivalent project-owned record.

## 2. Choose a proportionate strategy

Select a strategy based on project size, solo or team collaboration, release cadence, deployment model, review needs, and risk.

Possible patterns include:
- **Direct-to-default / trunk-based:** simple, small, or solo work with disciplined small commits and appropriate checks.
- **Short-lived task branches:** isolate features, fixes, experiments, and upgrades before integration.
- **Release/support branches:** maintain selected release lines when the project genuinely needs parallel support.
- **A more structured branching model:** use only when release coordination and concurrent work justify its additional complexity.

These are options, not a universal hierarchy. Document the selected model and why it fits. Do not create branches or process overhead without a useful isolation, review, release, or recovery purpose.

## 3. Branch roles and naming

A project may define categories such as:
- `main` or another project-defined default/integration branch.
- `feature/<short-description>` for a feature.
- `fix/<short-description>` for a defect.
- `upgrade/<short-description>` for a bounded upgrade.
- `experiment/<short-description>` for a time-boxed feasibility investigation.
- `release/<version>` for a maintained release line.
- `hotfix/<short-description>` for an urgent production correction.

These names are illustrative. The project's own convention takes precedence. Names should be descriptive, unique, consistent, and linked to a task/change reference where the project uses IDs. Do not reuse a branch for unrelated work.

## 4. Required pre-operation inspection

Before creating, switching, synchronizing, merging, rebasing, cherry-picking, deleting, or force-updating a branch, inspect what is relevant:
- Current branch and working-tree status.
- Uncommitted and untracked changes.
- Local and remote branch names and tracking/upstream relationships.
- Base and target branch identities.
- Recent commits, divergence, and unique commits.
- Existing pull/merge request or integration status where applicable.
- Branch protection and project-specific merge policy when available.

Do not assume the working tree is clean or that a branch name describes its actual contents. Preserve uncommitted work before switching or performing operations that could overwrite it.

## 5. Standard branch lifecycle

1. **Select:** identify the task/change and the branch strategy it follows.
2. **Choose base:** confirm the correct base branch and starting commit.
3. **Create or reuse:** create a purpose-specific branch or verify that an existing branch is appropriate, current enough, and free of unrelated work.
4. **Plan commit:** satisfy the change lifecycle's documentation-first gate. Commit the approved plan to the target project's canonical repository on the agreed working branch before meaningful implementation.
5. **Develop:** keep changes within scope and commits cohesive. Record plan changes and update/commit the project plan before proceeding with materially changed scope.
6. **Synchronize:** inspect upstream movement and divergence. Integrate changes using the project's documented method; resolve conflicts intentionally.
7. **Verify:** run the acceptance checks against the actual proposed integration result.
8. **Integrate:** use the project's approved pull request, merge, fast-forward, squash, rebase, or promotion process. Confirm the destination branch and resulting commit.
9. **Close:** reconcile project documentation and execution evidence. Delete a branch only when its work is safely integrated and it is no longer needed. Record branches retained for a reason.

For direct-to-default workflows, apply the same inspection, plan, verification, and closure discipline without creating an unnecessary branch.

## 6. Integration and merge requirements

Before integration:
- Confirm source branch, destination branch, intended commit range, and project merge policy.
- Confirm required reviews, automated checks, manual checks, and acceptance criteria.
- Inspect conflicts and ensure the branch is not unintentionally stale.
- Verify the proposed final state, including after conflict resolution.

After integration:
- Confirm the target branch and resulting commit or equivalent promotion reference.
- Verify the integrated destination state using the checks required by the project.
- Update the project's roadmap/task/state/execution records where affected.
- Record whether the source branch was deleted, retained, or converted into a maintenance branch.

A successful API response or merge button is evidence that an integration operation occurred; it is not by itself evidence that the resulting software works.

## 7. Protection, destructive operations, and recovery

- Protect default/shared integration branches with repository rules and required checks where supported and appropriate.
- Avoid direct commits to protected branches; follow the project's documented exception process if one exists.
- Never force-push or rewrite shared history without explicit user approval and a clear recovery plan.
- Never hard-reset, discard uncommitted work, or delete a branch with unique/unmerged commits without explicit approval.
- Before cleanup, check merged status, unique commits, open reviews, release/support use, and any external deployment dependency.
- For stale or diverged branches, inspect commit ancestry and content before choosing merge, rebase, cherry-pick, archive, or deletion.
- When conflicts occur, inspect both sides and preserve intended behavior; rerun relevant checks after resolution.

## 8. Branch closure criteria

A working branch may be considered closed when:
- Its intended changes are integrated through the project's approved method, or its work is explicitly abandoned/deferred with disposition recorded.
- The destination/integration result is confirmed.
- Required verification has been completed or remaining gaps are explicitly recorded.
- Project records point to the correct resulting state.
- The branch is deleted or intentionally retained with a documented reason.

Do not label a change `closed_verified` merely because its branch was merged. The full change-closure criteria in the agreement still apply.

## 9. Session handoff

When branch-based work remains active, record in the project repository:
- Current branch and its purpose.
- Base branch and synchronization state.
- Last confirmed commit.
- Uncommitted changes, if any.
- Checks performed and results.
- Integration status and blockers.
- Exact next branch operation.

A new session must inspect the live repository state rather than trusting a previous chat description.