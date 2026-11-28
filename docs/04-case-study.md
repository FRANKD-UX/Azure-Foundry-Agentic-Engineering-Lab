# 04 — Engineering case study

## Problem

A subscription-based coding agent was becoming a continuity risk for ongoing software development. The goal was to establish an alternative using available Azure AI infrastructure, retaining repository-aware tool execution and specialist delegation without depending on the original coding-agent subscription's usage window.

## Approach and decisions

| Decision | Rationale |
|---|---|
| Azure CLI after portal failure | Expose actionable provisioning errors and produce repeatable infrastructure steps |
| Unique custom domain | Resolve global naming collision without deleting unrelated resources |
| DeepSeek V4 Pro, Global Standard | GPT catalog entries had zero reported quota; DeepSeek could be deployed in the observed account |
| OpenCode 2 custom provider | Match the observed Chat Completions API rather than assume Responses API support |
| Session-scoped API credential | Avoid committing API keys in configuration or project files |
| Specialist decomposition | Test independent architecture, security and QA analysis with native subagents |
| Capacity tuning and sequential retry | Mitigate observed HTTP 429 throttling while retaining completed work |
| Billing profile and budget inspection | Verify credits exist and identify fallback-payment exposure before scaling |

## Results and limitations

The account provisioned successfully, a model was deployed and the local client completed authenticated repository assessments. Three specialist roles returned reports despite throttling. The configured throughput was increased fourfold, from 250,000 to 1,000,000 TPM. It did not eliminate throttling. One specialist reported 519 passing target-project tests; that result is not a test of this lab repository.

The case study relies on a user-operated lab and supplied execution transcript. It deliberately excludes actual endpoint hostnames, subscription identifiers, private repository paths, session IDs, customer information and financial account details. Raw telemetry and billing evidence are not attached; there is no independent reproduction or audited production outcome. No claim is made that all generated code was correct, credits covered all charges, model quality matched other frontier models, or sustained parallel execution succeeded without retries.

## Lessons learned

- Separate catalog discovery, deployment quota, inference throughput and billing eligibility. Each answers a different operational question.
- A portal validation event is not a deployment success. Verify the created resource and provisioning state directly.
- Use the API contract to select the client, not the marketing label "OpenAI-compatible" alone.
- Multi-agent orchestration increases context and request pressure. Measure and control concurrency rather than maximizing the number of agents.
- Evaluate agents by tool evidence, reproducible tests and governance compliance, not confidence in their final reports.
- Budget alerts do not stop consumption, and apparent zero cost immediately after inference is not evidence of free usage.

## CV-ready description

**Azure Foundry Agentic Engineering Lab | Cloud AI / DevSecOps / Agentic AI**

Designed and provisioned a Microsoft Foundry AI workload using Azure CLI; integrated DeepSeek V4 Pro with OpenCode 2 through an authenticated OpenAI-compatible endpoint. Validated native multi-agent repository assessment across architecture, security and QA roles, tuned configured inference throughput from 250K to 1M TPM, and implemented an operational approach to HTTP 429 recovery, secret handling and Azure cost governance. Documented reproducible deployment steps, acceptance criteria and unresolved production-readiness limitations.

## Interview discussion points

Explain the initial custom-domain collision, how CLI diagnostics isolated it, why zero quota changed model selection, why Chat Completions mattered for client integration, why throughput did not eliminate throttling, and why reported test results and zero billing costs require independent verification. These demonstrate troubleshooting and architecture judgement, not just familiarity with the Azure portal.
