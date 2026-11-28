# 02 — Agent orchestration and acceptance

## Execution model

The local primary agent delegates scoped work to native OpenCode child sessions. Architecture, security and QA roles inspect the same authorised repository, then the parent reconciles evidence. The specialists in this lab used the same Azure deployment; independent sessions do not imply independent models, independent credentials or independent security boundaries.

Start with one active specialist; increase concurrency only when throughput, reliability and spend support it. Make read-only reviewers genuinely restricted through supported tool permissions and an isolated filesystem where possible. Prompt restrictions alone are not a sandbox.

## Acceptance procedure

1. Capture the authorised repository root, HEAD, branch and worktree status using read-only Git commands.
2. Run the single-agent assessment. Compare actual terminal output and file paths with its summary.
3. Run the cross-branch recovery assessment. Distinguish local work, test success, remote CI, deployed artifacts, native acceptance, owner approval and merge status.
4. Run the three-role native delegation prompt. Record session identifiers privately, actual launch/completion times, attempts, tool calls and findings. Do not accept a simulated specialist dialogue as delegation evidence.
5. Reconcile disagreements against primary evidence; verify the final worktree is unchanged (and, if needed, inspect additional logs and filesystem changes). Run test commands separately only if authorised; they may write coverage, caches or generated files.

## Reported lab results

| Gate | Status | Evidence or limitation |
|---|---|---|
| Local authenticated inference | Observed pass | OpenCode returned repository-specific findings |
| Read-only repository discovery | Observed pass | Git commands and file reads shown in transcript; no independent post-run filesystem comparison |
| Cross-branch reasoning | Partial pass | Improved state recovery after correction prompt |
| Native subagent delegation | Observed pass | Three distinct specialist roles and child-session evidence |
| Sustained parallel execution | Partial | HTTP 429 interrupted concurrent work; retries were necessary |
| Target-project test verification | Reported pass | Agent reported 519 tests across 51 files, 94.81% statement coverage; raw results not independently archived here |
| Evidence reconciliation | Partial | Attempt counts and commit identifiers conflicted in summaries |
| Autonomous feature implementation | Not tested | No authorised implementation was part of this acceptance sequence |
| Production/security readiness | Not established | Hosted acceptance, permissions and isolation require separate testing |

The orchestrator reported approximately nine minutes total for a three-specialist assessment. This is an approximate observation, not a repeatable performance benchmark or comparison against another coding model.

## Rate limiting incident

Initial configured throughput was 250,000 TPM. Concurrent agents produced repeated HTTP 429 errors. Increasing to 1,000,000 TPM was a fourfold increase in configured throughput, not a fourfold verified performance gain. Errors persisted. The parent preserved successful findings and retried failed work with reduced scope and sequential scheduling; all three roles ultimately returned reports.

Recommended operating procedure:

- Respect `Retry-After` or other provider retry hints; otherwise use bounded exponential backoff with jitter.
- Limit simultaneous inference-heavy sessions and avoid duplicating repository context.
- Stop relaunching completed work; preserve child-session results and inspect partial failures.
- Capture 429 frequency, latency and token usage; check current applied quota and deployment metrics before tuning.
- Escalate persistent throttling rather than retry indefinitely. A request-rate or service-capacity constraint may exist alongside TPM limits.

## Evidence quality and corrections

The reports disagreed about whether QA succeeded on its first attempt, and used different baseline/HEAD values and manifest counts. These contradictions were not fully resolved. Recheck `git rev-parse HEAD`, count actual manifest entries and correlate tool logs with session identifiers. Unknown hosted configuration is not proof that it is absent. UUID uniqueness alone is not an authorisation guarantee; explicit installation/tenant scoping and negative tests are required. A transitive advisory is not proof of exploitability; assess reachability and severity independently.

The intended reusable agent governance framework is a separate project, not a delivered component of this lab.
