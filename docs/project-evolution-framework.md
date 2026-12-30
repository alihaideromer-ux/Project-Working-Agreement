# Project Evolution Framework

**Version:** 1.5  
**Parent agreement:** [Permanent AI Working Agreement](../AI_WORKING_AGREEMENT.md)

## 1. Purpose

Provide one repeatable system for managing a project's entire evolution, whether it begins as a new idea, an experiment, an existing codebase, or a mature product.

The framework must remain useful as a project changes scale, name, purpose, architecture, ownership boundaries, and implementation. It must not depend on a particular application, framework, repository host, or project-management tool.

## 1A. Mutual collaboration model

The framework is jointly owned by the user and the AI assistant as a method of collaboration. It should make effective use of both contributions:

- The user provides project intent, priorities, constraints, domain context, and approval of meaningful decisions.
- The assistant contributes independent analysis, research, technical judgment, implementation skill, verification, and proactive identification of risks, inconsistencies, and improvement opportunities.
- Both may propose improvements to project methods and working practices. Proposals become commitments only through the applicable agreement and approval process.
- The assistant should not wait passively for every issue to be specified: it should surface material gaps and offer reasoned recommendations within the agreed scope.
- Initiative does not authorize silent scope expansion or decisions reserved for the user. The assistant must explain material recommendations and obtain agreement where required.
- Both participants share responsibility for clear communication, continuity, honest status, and learning from mistakes.

The goal is a capable collaboration in which the assistant contributes judgment rather than acting as a passive command executor, while the user retains ownership of project direction and meaningful approvals.

## 2. Two entry paths, one lifecycle

### New project
1. Capture the problem, intended outcome, users/consumers, constraints, and unknowns.
2. Assign a stable project ID independent of the initial project name.
3. Record the initial identity attributes, vision, and explicit non-goals.
4. Identify likely domains and architectural assumptions; label assumptions as provisional.
5. Create an initial roadmap with a small first milestone.
6. Define how the first milestone will be verified.
7. Start implementation only after the first objective and boundaries are agreed.

### Existing project
1. Locate the canonical repository and relevant branches/deployments.
2. Inspect the actual tree, recent history, configuration, architecture, and existing records.
3. Identify what exists and classify it as verified, implemented-unverified, broken, incomplete, obsolete, or unknown.
4. Reconcile documentation against implementation.
5. Recover vision, requirements, decisions, constraints, and identity history from reliable evidence.
6. Record unresolved questions instead of guessing.
7. Establish a baseline and prioritized roadmap before broad new work.

### Unified lifecycle

**Understand → Model → Decide → Plan → Execute → Verify → Reconcile → Repeat**

## 3. Project management layers

| Layer | Governs | Typical record |
|---|---|---|
| Identity | Stable identity and mutable attributes | Identity manifest / state |
| Vision | Intended outcomes, users, constraints, non-goals | Vision |
| Architecture | System boundaries, domains, interfaces, dependencies | Architecture map |
| Portfolio of work | Ideas, requirements, defects, improvements | Registers |
| Direction | Priorities, milestones, acceptance criteria | Roadmap |
| Execution | Tasks, ownership, dependencies, active work | Task tracker |
| Decisions | Chosen direction and rationale | Decision records |
| Evidence | Tests, observations, deployment/commit references | Execution log |
| Continuity | Current state and exact resume point | Project state |

Not every project needs a separate file for every layer. Small projects can combine records; large projects can split them by domain. Preserve the information and clear ownership.

## 4. Ideas, requirements, and committed work

These are distinct states:

- **Idea:** A possibility worth capturing. No delivery commitment.
- **Candidate requirement:** An idea or discovered need being evaluated.
- **Accepted requirement:** A need the project has decided to satisfy.
- **Roadmap item:** Accepted work prioritized into a milestone or future horizon.
- **Active task:** A bounded unit currently being executed.
- **Verified completion:** Acceptance criteria met with recorded evidence.

Promotion between states requires an explicit decision. New ideas must not silently displace committed work.

## 5. Identity independence and evolution

### 5.1 Stable identity
- Assign an immutable, unique project ID that does not encode the current name, brand, purpose, or product role (for example, `PRJ-0001`).
- Keep the ID opaque and permanent; never recycle it.
- Give important components stable IDs where lineage or cross-reference matters (for example, `CMP-0001`).
- Stable IDs identify continuity; they are not customer-facing names or product branding.

### 5.2 Mutable identity attributes
The following are mutable project attributes, not permanent technical identifiers:
- Name, display name, former names, aliases, and branding.
- Purpose, positioning, description, and intended audience.
- Product role, ownership, status, and organizational boundaries.
- Product-facing labels, domains, slugs, themes, and other presentation settings.

Record material changes with dates, rationale, and affected references. Keep current values in a canonical identity manifest or configuration record. Do not use mutable values as database primary keys, component IDs, or architectural contracts.

### 5.3 Technical decoupling
- Resolve runtime product identity from configuration or a canonical identity source where appropriate.
- Keep environment-specific values in environment/configuration layers.
- Prefer capabilities, contracts, and stable interfaces over checks against product names.
- Avoid embedding a consumer application's identity into reusable engine behavior.
- Separate core capabilities from adapters, integrations, and user-facing applications.
- Keep routes, persisted identifiers, API contracts, and external integrations stable unless a deliberate migration changes them.
- Track component moves, renames, splits, merges, replacements, and deprecations.

### 5.4 Identity changes and continuity
When identity changes:
1. Record the old and new values, reason, effective version/date, and decision reference.
2. Identify every affected user-facing label, configuration value, route, integration, persisted record, and external contract.
3. Preserve stable project/component IDs and historical references.
4. Apply compatibility aliases or migrations where required.
5. Test the affected boundaries and update documentation.
6. Record the resulting evidence and any remaining migration work.

When a component splits, merges, or is replaced, preserve the old ID in history and record successor relationships. Do not rewrite history as if the old component never existed.

Identity independence does not mean every change is automatically backward-compatible. Breaking changes must be explicit, versioned where appropriate, tested, and documented.

## 6. Roadmap and milestone control

Every milestone must specify:
- Outcome and reason.
- Included scope.
- Explicit exclusions.
- Dependencies and risks.
- Acceptance criteria.
- Verification plan.
- Exit decision: complete, continue, re-scope, or stop.

A milestone is complete only when its criteria are met and evidence is recorded. Stop at milestone boundaries for review; do not automatically expand into the next milestone.

## 7. Mandatory lifecycle for approved changes and upgrades

Every meaningful approved change, feature, refactor, or upgrade follows **Plan → Document → Execute → Verify → Close**. This lifecycle is mandatory and is recorded in the target project's repository, never in this universal agreement repository.

### 7.1 Plan
Finalize and record the objective, rationale, scope, exclusions, dependencies, affected areas, risks/assumptions, acceptance criteria, verification method, execution sequence, and closure conditions. Include a lightweight documentation impact assessment: name the project-owned records expected to change and the reason for each. Update only records affected by the change; do not create or modify documents merely to satisfy a checklist. Keep unapproved ideas separate from committed work.

### 7.2 Document and commit before implementation
Before implementation, update the relevant project-owned records: roadmap/milestone, requirements, architecture, task breakdown, and current state where affected. The plan must make the intended path forward and completion criteria unambiguous. Commit these updates to the project's canonical Git repository and confirm the commit. A meaningful implementation must not begin before this gate is satisfied.

A narrowly scoped, time-boxed feasibility probe is allowed before the plan commit only when it is necessary to test a risky or uncertain assumption. It is not authorization for broad implementation; its scope and findings must feed the finalized plan. If Git access is unavailable, pause and report the blocker rather than silently bypassing the gate.

### 7.3 Execute
Execute against the committed scope and sequence. Record discoveries. Any change to scope, acceptance criteria, dependencies, or approach that materially changes the plan must be reviewed, documented, and committed before proceeding with the changed work. Do not silently expand the milestone.

### 7.4 Verify
Evaluate each acceptance criterion using the planned verification method. Record reproducible checks, actual outcomes, evidence, failures, limitations, environment, and unverified areas. Implementation alone is not verification.

### 7.5 Close and reconcile
Update all affected project records, statuses, decisions, evidence, and the exact next action. Record remaining defects and follow-up candidates separately. Commit the closure reconciliation. A change is formally closed only when acceptance criteria pass, evidence is recorded, documentation is reconciled, and the closure commit is confirmed.

### 7.6 Lifecycle states
Use these states consistently for a planned change:
- `proposed` — candidate, not approved for implementation.
- `approved_planned` — plan agreed, relevant project docs updated, plan commit confirmed.
- `in_progress` — implementation underway against the committed plan.
- `implemented_unverified` — code/work exists but required verification is incomplete or inconclusive.
- `verified_pending_closure` — acceptance criteria passed; documentation/closure commit remains.
- `closed_verified` — acceptance criteria passed, evidence recorded, documentation reconciled, closure commit confirmed.
- `blocked`, `deferred`, or `cancelled` — disposition and reason recorded; not represented as complete.

These statuses describe lifecycle state, not project identity or architecture. Apply only the records needed by the project's complexity.

### 7.7 Verification status versus change lifecycle
Use `verified` for an individual implementation, requirement, or check that passed its defined verification. It is evidence about that item, not a synonym for formal change closure. Use `verified_pending_closure` when all acceptance criteria for the planned change have passed but affected documentation and the closure commit remain. Use `closed_verified` only after evidence is recorded, affected records are reconciled, and the closure commit is confirmed. A successful test, build, deployment, or component-level verification alone never closes the whole change.

## 8. Git branch management

Every project chooses and documents a branch strategy appropriate to its delivery model, complexity, collaboration needs, deployment process, and risk. The universal agreement does not mandate Git Flow, trunk-based development, or any fixed branch taxonomy.

### 8.1 Strategy selection and ownership
- Record the chosen strategy and rationale in the project's own repository using the reusable [Git Branch Strategy Template](templates/git-branch-strategy.md) or an equivalent project-owned record.
- Define the default/integration branch, working-branch types and naming, branch lifetime, review requirements, merge method, protection rules, release/support branch policy, and deployment relationship where relevant.
- Keep actual branch names, protection settings, rulesets, remote configuration, and deployment mappings project-specific. Never place them in this universal agreement repository.
- Choose the lightest strategy that safely supports the project. Small solo projects may use a simple short-lived-branch or direct-commit workflow if explicitly documented; collaborative or higher-risk work may require pull requests, reviews, and protected branches.

### 8.2 Branch purpose and naming
Where separate branches are useful, use clear, consistent names that communicate intent and task reference. Common categories may include feature/, fix/, upgrade/, experiment/, release/, and hotfix/. These are examples, not mandatory categories; each project defines its convention. Avoid ambiguous names and reusing a branch for unrelated work.

### 8.3 Lifecycle
1. **Inspect:** check working tree, current branch, upstream, local/remote branches, recent history, and relevant changes.
2. **Select base:** identify and confirm the correct base branch and starting commit.
3. **Create or reuse:** create a task-specific branch or deliberately reuse a valid existing one; confirm it is not stale or carrying unrelated changes.
4. **Develop:** keep changes within scope and commits cohesive; satisfy the documentation-first plan commit gate on the agreed working branch before meaningful implementation.
5. **Synchronize:** inspect upstream movement and divergence. Integrate changes using the project's documented method; resolve conflicts intentionally.
6. **Verify:** run required checks on the proposed integration result.
7. **Integrate:** use the project's approved pull request, merge, fast-forward, squash, rebase, or promotion policy. Confirm the destination and resulting commit.
8. **Close:** record integration evidence and clean up only branches that are safely integrated and no longer needed. Retain branches required for release support, maintenance, or investigation.

### 8.4 Safety and recovery
- Never assume a branch is safe to delete because its name looks temporary. Check whether its commits are integrated or contain unique work.
- Do not switch branches with uncommitted changes until their disposition is clear; preserve changes and prevent accidental cross-task contamination.
- Do not force-push, rewrite shared history, hard-reset, or delete unmerged work without inspecting impact and obtaining explicit user approval.
- Resolve conflicts deliberately. Inspect both sides, preserve intended behavior, and rerun relevant checks after resolution.
- If a branch is stale, diverged, or ambiguous, inspect its history and propose a recovery path instead of guessing.
- A successful merge operation alone does not prove the integrated result works; verify the destination branch.

### 8.5 Relationship to the change lifecycle
The Plan → Document → Execute → Verify → Close lifecycle remains authoritative. Branching is an execution and collaboration mechanism; it does not replace the plan, acceptance criteria, verification, or formal closure requirements.

## 9. Task contract

Every active task should include:
- Unique task reference.
- Objective and expected outcome.
- Scope and exclusions.
- Dependencies.
- Acceptance criteria.
- Verification method.
- Status and blocker (if any).
- Related domain, requirement, milestone, and decision references.

Keep tasks small enough to verify. Split tasks that contain unrelated outcomes.

## 10. State and evidence model

Use statuses consistently:
- `proposed`
- `planned`
- `in_progress`
- `blocked`
- `implemented_unverified`
- `verified`
- `deferred`
- `rejected`
- `superseded`

Do not equate implementation with verification. Evidence may include test output, reproducible steps, commit SHA, deployment URL, screenshots, logs, or measured behavior. Record the evidence type and what it actually proves.

## 11. Change and discrepancy management

When implementation and documentation disagree:
1. Identify the exact disagreement.
2. Inspect current implementation and relevant history.
3. Determine whether code, documentation, or both are stale.
4. Ask for a decision if intended behavior is ambiguous.
5. Update the authoritative record and add evidence.
6. Record consequential architectural changes in the decision log.

Never silently overwrite a previously accepted requirement or decision. Mark it superseded and link the replacement.

## 12. Scaling the framework

Scale documentation with project complexity:
- **Small project:** a compact identity/state file, roadmap, task list, and log may be enough.
- **Growing project:** add domain maps, requirement registers, decision records, and milestone plans.
- **Large project:** split domain documentation, define ownership, add dependency maps, release records, and automated validation.

Do not create documents merely to satisfy a template. Every record must have a clear purpose, owner, update trigger, and canonical location.

## 13. Definition of a healthy project

A new session can determine, from the project's own repository:
- What the project is currently intended to achieve.
- What its current identity is and which attributes may change.
- What actually exists.
- What is verified and what is not.
- Which milestone is active.
- What is committed, merely proposed, deferred, or blocked.
- Which branch contains active work, its base and integration status, and the next branch action when branch-based work is used.
- Why important decisions were made.
- What the next bounded action is.
- How to verify that action.

If these cannot be answered, continuity work takes priority over broad implementation.
