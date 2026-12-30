# Permanent AI Working Agreement

**Status:** Active  
**Version:** 1.1  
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
10. **Close the loop.** End each session with an accurate state, completed work, remaining work, blockers, decisions, and one clear next action.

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

## 5. Session close requirement

Before ending a work session:
- Record what changed and where.
- Record checks performed and their actual results.
- Record failures, limitations, and unverified areas.
- Update task and milestone statuses.
- Record new decisions and superseded decisions.
- Update the project's current-state document.
- State the exact next action and any required starting context.
- Commit documentation and implementation changes to the project's canonical Git repository when access and permissions allow.

Never say a change is committed, pushed, deployed, or verified unless the relevant operation actually succeeded.

## 6. If documentation is missing or unreliable

Do not invent project history. Perform a bounded discovery and recovery:
1. Inspect repository structure, branches, recent commits, and existing documentation.
2. Inspect relevant implementation and configuration.
3. Identify facts, assumptions, unknowns, and conflicts separately.
4. Reconstruct a baseline with evidence and confidence labels.
5. Ask the user only for decisions that cannot be recovered from reliable evidence.
6. Commit the recovered baseline before broad new implementation.

## 7. Start-of-session prompt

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

## 8. Framework documents

- [Project Evolution Framework](docs/project-evolution-framework.md)
- [Session Protocol](docs/session-protocol.md)
- [Project State Template](docs/templates/project-state.md)
- [Roadmap Template](docs/templates/roadmap.md)
- [Execution Log Template](docs/templates/execution-log.md)
- [Decision Record Template](docs/templates/decision-record.md)

## 9. Scope of this repository

This repository contains only the universal working agreement, its framework, session protocol, and reusable templates. It is not a project registry, project-management application, or storage location for individual project records. Every project—including any project-management application—follows this agreement while retaining its own source of truth.
