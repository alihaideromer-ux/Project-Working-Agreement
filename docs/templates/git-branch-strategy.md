# Project Git Branch Strategy

> This is a reusable template. Copy it into the individual project's own repository and fill it with that project's actual choices. Do not store project-specific branch settings or names in the universal agreement repository.

## Strategy decision
- **Selected branching model:** direct-to-default | trunk-based | short-lived task branches | release branches | other
- **Rationale:**
- **Project repository:**
- **Decision reference / date:**
- **Last reviewed:**

## Branch roles
| Role | Naming convention | Purpose | Lifetime | Base / source |
|---|---|---|---|---|
| Default / integration | | | long-lived | |
| Feature | | | short-lived | |
| Fix | | | short-lived | |
| Upgrade | | | | |
| Experiment | | | time-boxed | |
| Release / support | | | as needed | |

Remove roles the project does not use. Add only those it needs.

## Integration policy
- **Default branch:**
- **Allowed integration methods:** merge commit | squash | rebase | fast-forward | promotion | other
- **Pull/merge request required:**
- **Review requirements:**
- **Required automated checks:**
- **Required manual checks:**
- **Conflict-resolution expectations:**
- **Post-integration verification:**

## Protection and permissions
- **Protected branches:**
- **Required status checks:**
- **Required approvals:**
- **Direct-push policy:**
- **Force-push policy:**
- **Deletion policy:**
- **Exception / emergency procedure:**

## Release and deployment relationship
- **Branches that trigger deployments:**
- **Release branch policy:**
- **Hotfix policy:**
- **Tag/version policy:**
- **Backport/cherry-pick policy:**

## Operational checklist
- [ ] Inspect current branch and working tree before branch operations.
- [ ] Confirm the base and destination branches.
- [ ] Preserve uncommitted work before switching or rewriting.
- [ ] Commit the approved plan before meaningful implementation.
- [ ] Keep branch scope and commits cohesive.
- [ ] Synchronize using the documented method.
- [ ] Run required checks on the proposed integration result.
- [ ] Confirm destination branch and integration commit.
- [ ] Reconcile project records.
- [ ] Delete only safely integrated, unnecessary branches.
- [ ] Record any intentionally retained branches and why.

## Current branch inventory (optional)
| Branch | Role / purpose | Base | Owner | Last activity | Integration status | Retain / cleanup reason |
|---|---|---|---|---|---|---|