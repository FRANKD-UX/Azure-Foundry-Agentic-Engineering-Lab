# Acceptance prompts

Run only on a synthetic or authorised repository with appropriate tool permissions. These are prompt-level instructions, not security enforcement.

## Single-agent read-only assessment

Perform an evidence-based engineering assessment of the current repository. Execute `pwd`, `git status --short`, `git branch --show-current` and `git rev-parse HEAD`. Read applicable repository guidance and tracking documents. Summarise architecture, current implementation, blockers and the next recommended task. Report actual commands and relevant evidence. Mark unverified items UNKNOWN. Do not modify files, install dependencies, commit, push, deploy, expose credentials or perform external mutations. Stop and await authorisation.

## Cross-branch recovery assessment

Discover existing Git worktrees and branch ancestry without changing checkout state. Inspect branch-specific guidance and execution records. Distinguish local implementation, automated tests, remote CI, hosted deployment, native acceptance, owner approval and merge status. Resolve contradictory commit and branch claims against Git evidence. Identify the latest verified handover, prerequisites and next task. Historical documentation alone does not establish missing authorisation. Do not assume authorisation where it is unverified. No mutation or deployment is allowed.

## Multi-agent acceptance

Use native subagent delegation, not simulated roles. Launch independent architecture, security and QA specialists; start sequentially and increase concurrency only within verified rate limits. Give each bounded deliverables and the same authorised worktree and commit. Review architecture and integration boundaries, tenant/authentication controls and dependency risks, and test evidence and release criteria respectively. No writes, installs, deployments, pushes, credentials or database mutations. Do not run tests that generate files without owner approval.

Record actual child session identifiers privately, model names, attempts, launch/completion times, tool evidence and unresolved contradictions. Preserve completed results, queue failed work and respect provider retry intervals with bounded exponential backoff. Recheck the final baseline and worktree status. Consolidate the findings and distinguish observed, reported and unverified results. If native delegation is unavailable, state the limitation; do not imitate specialists. Stop after reporting.
