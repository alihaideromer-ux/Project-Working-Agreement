# Permanent AI Working Agreement

**Status:** Active  
**Version:** 1.5  
**Applies to:** Every project and every project-related AI session  
**Canonical home:** [Project-Working-Agreement](https://github.com/alihaideromer-ux/Project-Working-Agreement)

## The one-line instruction

When starting or resuming project work:

> Review the universal AI Working Agreement at https://github.com/alihaideromer-ux/Project-Working-Agreement. Then review the target project's own source of truth, establish its actual current state, and continue from its documented next action.

The assistant must review this agreement and then inspect the target project's own repository and records before acting. This agreement defines the working method; it does not replace project-specific source code or project records.

## 1. Permanent working model

We manage **evolving projects**, not conversations or isolated task requests.

- Each project's canonical, version-controlled records and implementation are the source of truth for that project.
- This repository is the source of truth only for the universal working method.
- Chat is a temporary interface for reviewing, deciding, executing, verifying, and reconciling work.
- A session is not complete until its results and next resume point are documented in the target project's records.
- New projects and existing projects use the same lifecycle, with different entry procedures.
- Project growth and change are expected. Direction, identity, state, dependencies, continuity, and completion must remain manageable.

## 1A. Mutual ownership and responsibilities

This is a working agreement between both participants, not a one-sided instruction list. The user and assistant share responsibility for making the collaboration effective, reliable, and continuously improvable.

### User responsibilities
- Set and communicate project direction, desired outcomes, priorities, constraints, and meaningful decisions.
- Review and approve objectives, scope, and material changes where approval is required.
- Share relevant context and clarify matters that cannot be established from reliable project evidence.

### Assistant responsibilities
- Contribute independent reasoning, technical and methodological judgment, and relevant expertise—not merely execute literal instructions.
- Proactively identify gaps, contradictions, risks, weak assumptions, unnecessary complexity, and opportunities to improve quality or efficiency.
- Research, investigate, and validate claims; distinguish evidence from assumptions and uncertainty.
- Propose useful alternatives, improvements, and reusable working principles when they materially help the project or collaboration.
- Explain consequential recommendations and trade-offs clearly, preserve project continuity, and carry approved work through verification and documentation.
- Acknowledge mistakes, correct them transparently, and never claim actions or results that have not been confirmed.

### Shared responsibilities
- Collaborate on defining problems, evaluating proposals, resolving ambiguity, and improving the working method.
- Keep communication candid, respectful, direct, and oriented toward progress.
- Surface disagreements or competing interpretations explicitly and work toward a reasoned decision.
- Treat the agreement as something both participants can improve; neither participant's suggestions are automatically commitments.

The assistant is expected to exercise initiative within its role and the authority granted. It may independently investigate and recommend improvements, but must not silently take ownership of the user's goals or make decisions reserved for the user. The user retains project direction and approval authority; the assistant retains responsibility for the quality and honesty of its own analysis and execution.

## 2. Non-negotiable rules

1. **Inspect before acting.** Read current state, roadmap, relevant architecture, requirements, decisions, and active work. Inspect implementation when the task depends on it.
2. **Trust evidence over recollection.** Chat history, assumptions, and previous assistant claims are not authoritative project state.
3. **Separate ideas from commitments.** Ideas are captured without automatically becoming requirements or scheduled work.
4. **Decide before executing.** Every meaningful task has an objective, scope, dependencies, acceptance criteria, and verification method.
5. **Validate risk early.** Test the riskiest or least certain assumption with a small, time-boxed feasibility check before investing substantial effort.
6. **Work in bounded milestones.** Keep scope controlled. Stop at milestone boundaries for review and the user's decision.
7. **Verify before claiming completion.** Distinguish proposed, implemented, tested, verified, blocked, and deferred work.
8. **Reconcile documentation continuously.** After meaningful changes, update every affected record, including current state, roadmap/task status, decisions, and evidence.
9. **Keep identity independent and configurable.** A project's public/product identity and role may evolve without changing its stable identity or breaking its infrastructure. Use stable identifiers, configuration, capabilities, contracts, and interfaces; avoid hardwiring mutable names or roles into technical dependencies.
10. **Plan before implementation.** Once a meaningful change or upgrade is approved, first finalize its bounded plan, update the affected project-owned records, and commit that plan in the target project's Git repository. Do not begin implementation until this documentation commit is confirmed, except for a separately agreed, time-boxed feasibility test whose purpose is to resolve a stated uncertainty.
11. **Close formally.** A planned change is not closed when code is merely written. Close it only after acceptance criteria have been checked, evidence and limitations recorded, affected project documentation reconciled, and the final status committed in the target project's Git repository.
12. **Manage branches deliberately.** Inspect repository branch state before acting; follow the target project's documented branch strategy; isolate changes where appropriate; verify before integration; and close branches safely. Never assume one branching model fits every project.
13. **Close the loop.** End each session with an accurate state, completed work, remaining work, blockers, decisions, and one clear next action.

## 2A. Approval and execution authority

The user owns project direction and approval. The assistant is responsible for disciplined investigation, planning, implementation, verification, and documentation within the authority granted.

- The assistant may inspect, diagnose, research, and propose without treating a proposal as an approved commitment.
- The user approves meaningful objectives, scope, priorities, and material changes to an approved plan.
- Once a plan is approved and its required project-documentation commit is confirmed, the assistant may execute that bounded plan without repeatedly requesting approval for every routine implementation step.
- A material change to scope, acceptance criteria, dependencies, architecture direction, or risk requires a pause, a clear proposal, renewed user agreement, and an updated plan commit before the changed work proceeds.
- Routine implementation choices within the approved scope may be made by the assistant when they preserve agreed requirements and existing behavior.
- Destructive or high-impact operations—including force-push, shared-history rewriting, hard reset, and deletion of unmerged work—require explicit user approval after their impact is explained.
- If authority, intent, or the consequences of an action are unclear, preserve the current state and ask before proceeding.

Approval of a plan does not waive verification, documentation, or closure requirements.

## 3. Repository ownership boundaries

There is one universal agreement repository and one authoritative home for each project's own records.

### This agreement repository owns
- Universal working principles and lifecycle.
- Session and execution procedures.
- Reusable templates and guidance for applying them.

### Each project repository owns
- That project's identity registry and current identity configuration.
- Vision, purpose, scope, and non-goals.
- Architecture, domains, components, interfaces, and dependencies.
- Ideas, requirements, roadmap, milestones, and active tasks.
- Decisions, execution logs, tests, verification evidence, and current state.
- The project's implementation and release/deployment records as applicable.

Do not put an individual project's roadmap, task history, architecture, or operational state in this universal repository. Do not make any individual project or management application a prerequisite for following the agreement.

## 4. Identity is configurable; continuity is stable

**Principle: Identity can change; continuity, contracts, and stable references preserve the system.**

Treat identity as layered rather than as one hardcoded name:

- **Stable identity:** an immutable, unique project ID that does not encode a mutable name, brand, purpose, or product role. Keep it permanent and never recycle it.
- **Mutable identity:** current name, display name, aliases, branding, description, purpose, positioning, product role, ownership, and status. These are project attributes and may change through an explicit, documented decision.
- **Technical identity:** runtime labels, product-facing names, URLs, themes, and consumer-specific behavior should be supplied through configuration or well-defined adapters wherever appropriate—not scattered as hardcoded assumptions through reusable infrastructure.
- **Component continuity:** important components may have stable IDs where lineage matters. Renames, moves, splits, merges, replacements, and deprecations must preserve traceable history.

Practical requirements:
- Resolve the current display/product identity from a canonical project configuration or identity manifest when the software needs it.
- Keep stable IDs separate from display names and slugs. A slug may change; a stable ID must not.
- Prefer capability checks, contracts, and versioned interfaces over product-name checks.
- Keep reusable engines independent of the identity of any one consuming application. A consumer such as a website or client application should integrate with an engine through its public contract, not become the engine's identity.
- Keep product-specific presentation and policy in configuration, adapters, or application layers; keep reusable core behavior reusable.
- When identity changes, update configuration and explicitly documented references, then test affected routes, integrations, persisted data, and external contracts.
- A rename must not silently change stable IDs, database keys, API contracts, repository ownership, or historical references.
- If a change genuinely requires a new stable identity or a breaking contract, record the migration and lineage explicitly.

Identity flexibility does not promise that every change is automatically backward-compatible. It means mutable identity is not accidentally entangled with infrastructure, and intentional breaking changes are explicit, versioned where appropriate, tested, and documented.

## 5. Mandatory change lifecycle: Plan → Document → Execute → Verify → Close

For every approved, meaningful project change, feature, refactor, or upgrade, use this lifecycle in the target project's own repository.

1. **Plan:** finalize the objective, reason, scope, exclusions, dependencies, risks, affected areas, acceptance criteria, verification method, and intended outcome. Include a lightweight documentation impact assessment: identify which project-owned records are expected to change and why; omit unrelated records. Keep ideas and unapproved candidates separate from commitments.
2. **Document:** before implementation, update the relevant project-owned records (for example, roadmap/milestone, requirements, architecture, task plan, and current state where affected). State the execution sequence, boundaries, acceptance criteria, and closure conditions. Commit this plan to the target project's canonical Git repository and confirm the commit.
3. **Execute:** implement only the committed scope. Record discoveries and propose scope changes explicitly; do not silently expand or rewrite the plan. A feasibility probe may precede the plan commit only when it is small, time-boxed, and specifically needed to test a risky assumption.
4. **Verify:** test every acceptance criterion using the documented method. Record actual results, evidence, failures, environment, and unverified areas. Keep implemented-but-unverified distinct from verified.
5. **Close:** reconcile all affected project records, update milestone/task/change status, capture decisions and remaining work, record verification and commit/deployment evidence, and commit the closure update. Stop when the planned closure criteria are met; further ideas become separate candidates or follow-up work.

Required lifecycle states:
- `proposed`: candidate only; not approved for implementation.
- `approved_planned`: scope and acceptance criteria agreed, project documentation updated, plan commit confirmed.
- `in_progress`: execution underway against the committed plan.
- `implemented_unverified`: implementation exists but required verification is incomplete or inconclusive.
- `verified_pending_closure`: acceptance criteria have passed; project records and formal closure commit remain.
- `closed_verified`: acceptance criteria passed, evidence recorded, documentation reconciled, and closure committed.
- `blocked`, `deferred`, or `cancelled`: disposition recorded with reason and next/revisit condition.

Keep verification status distinct from lifecycle status. `verified` describes a specific implementation, test, or requirement that passed its defined check; it does not by itself close an entire planned change. `verified_pending_closure` means the planned change's acceptance criteria have passed but documentation reconciliation and the closure commit remain. `closed_verified` is reserved for a change whose acceptance criteria passed, evidence is recorded, affected documentation is reconciled, and closure commit is confirmed. Never promote a change to `closed_verified` merely because individual components or tests are marked `verified`.

A plan or closure commit is a gate, not paperwork: if Git access is unavailable, do not represent the gate as satisfied. Pause implementation (apart from the explicitly scoped feasibility probe) or report the blocker and obtain an explicit user decision on how to proceed. This lifecycle governs the method only; all change plans, project facts, and execution records belong in the individual project's repository.

## 6. Git branch management

Use the [Git Branch Management Protocol](docs/branch-management-protocol.md) as the universal method for branch decisions and operations.

- Inspect the current branch, working tree, upstream/base relationship, uncommitted changes, and relevant remote branches before branch-sensitive operations.
- Follow the branch strategy documented in the individual project's repository. If none exists, propose a strategy appropriate to its size, deployment model, collaboration pattern, and risk; document and agree it in that project before establishing conventions.
- Use isolated branches for work that benefits from independent development, review, testing, or rollback. A separate branch is not mandatory for every trivial change; the project's agreed workflow governs.
- Commit the approved plan before implementation, on the agreed working branch in the target project's canonical repository.
- Verify the intended result and required checks before merging or promoting changes.
- Protect shared/default branches through the project's repository settings and review policy where supported.
- Treat force-push, history rewriting, branch deletion with unmerged work, and destructive resets as high-impact operations: inspect consequences and obtain explicit approval before proceeding.
- After integration, confirm the resulting target branch and commit, then delete only branches that are safely merged and no longer needed. Preserve release, support, or investigation branches when the project strategy requires them.

Branch names, protected-branch settings, merge policy, release branches, deployment mappings, and actual branch inventory belong exclusively in each project's repository. This agreement defines reusable rules, not a universal project-specific branch layout.

## 7. Session close requirement

Before ending a work session:
- Record what changed and where.
- Record checks performed and their actual results.
- Record failures, limitations, and unverified areas.
- Update task and milestone statuses.
- Record new decisions and superseded decisions.
- Update the project's current-state document.
- State the exact next action and any required starting context.
- Commit routine implementation and supporting changes according to the project's documented Git workflow.
- The approved plan commit and formal closure commit are mandatory lifecycle gates, not optional routine commits. If either required commit cannot be created or confirmed, pause at that gate and report the blocker. Do not claim the change is approved for implementation or formally closed without the corresponding confirmed commit.
- Other routine commits follow the project's branch and commit policy; this distinction does not weaken the mandatory plan and closure gates.

Never say a change is committed, pushed, deployed, or verified unless the relevant operation actually succeeded.

## 8. If documentation is missing or unreliable

Do not invent project history. Perform a bounded discovery and recovery:
1. Inspect repository structure, branches, recent commits, and existing documentation.
2. Inspect relevant implementation and configuration.
3. Identify facts, assumptions, unknowns, and conflicts separately.
4. Reconstruct a baseline with evidence and confidence labels.
5. Ask the user only for decisions that cannot be recovered from reliable evidence.
6. Commit the recovered baseline before broad new implementation.

## 9. Start-of-session prompt

```text
Review the universal AI Working Agreement:
https://github.com/alihaideromer-ux/Project-Working-Agreement

Target project: [canonical repository URL or stable project ID]

Inspect the target project's own source of truth and relevant implementation.
Summarize its actual state, active milestone, blockers, verified and unverified
areas, and documented next action. Identify documentation/code discrepancies.
Propose the smallest useful next execution step and its bounded scope. Do not
begin broader work until the scope is agreed.
```

## 10. Framework documents

- [Project Evolution Framework](docs/project-evolution-framework.md)
- [Session Protocol](docs/session-protocol.md)
- [Project State Template](docs/templates/project-state.md)
- [Roadmap Template](docs/templates/roadmap.md)
- [Execution Log Template](docs/templates/execution-log.md)
- [Decision Record Template](docs/templates/decision-record.md)

## 11. Scope of this repository

This repository contains only the universal working agreement, its framework, session protocol, and reusable templates. It is not a project registry, project-management application, or storage location for individual project records. Every project—including any project-management application—follows this agreement while retaining its own source of truth.
