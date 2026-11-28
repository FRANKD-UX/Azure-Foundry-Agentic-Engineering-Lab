# Azure Foundry Agentic Engineering Lab

> Cloud AI workload provisioning, autonomous developer tooling, multi-agent orchestration and operational governance.

**Lab date:** 28 November 2026 · **Status:** functional proof of concept, not production-certified.

## Executive summary

This hands-on lab demonstrates how to deploy a managed model in Microsoft Foundry and connect it to a local autonomous coding agent on Ubuntu. The engineering objective was to establish a provider-independent development workflow using Azure-hosted inference, with traceable repository analysis, specialist delegation and cost controls.

The implementation recovered from a portal provisioning failure using Azure CLI, evaluated model availability independently of quota, selected a deployable DeepSeek V4 Pro model, configured OpenCode 2 and exercised independent specialist sessions against a software engineering repository. The team addressed HTTP 429 throttling through capacity tuning and sequential retry.

## Architecture

```mermaid
flowchart LR
    U[Developer / owner] --> O[OpenCode 2 on Ubuntu]
    O --> A[Architecture analyst]
    O --> S[Security analyst]
    O --> Q[QA analyst]
    O --> R[(Local Git worktree)]
    A --> R
    S --> R
    Q --> R
    O -->|HTTPS Chat Completions| F[Microsoft Foundry]
    A -->|Inference via client| F
    S -->|Inference via client| F
    Q -->|Inference via client| F
    F --> D[DeepSeek V4 Pro / Global Standard]
    F -. usage and charges .-> C[Azure Cost Management]
    C -. budget notification .-> U
```

The diagram is logical: subagents run through the local OpenCode client, not through hosted Foundry Agent Service. They share the model deployment's rate limits. The repository is inspected locally, but relevant source and tool output may be transmitted to the inference endpoint; review data-handling policies before using confidential code.

## Demonstrated outcomes

| Area | Outcome |
|---|---|
| Azure resource provisioning | Successful via Azure CLI; confirmed in portal |
| Model deployment | DeepSeek V4 Pro, Global Standard |
| Model inference | Playground response and local OpenCode requests succeeded |
| Agent tooling | OpenCode v2.4.2 recognised custom provider and executed repository assessments |
| Orchestration | Three independent specialist roles completed; retries required |
| Throughput | Configured from 250,000 to 1,000,000 TPM; throttling still observed |
| Quality validation | Agent reported 519 passing tests across 51 files in the target project; not independently reproduced for this public case study |
| Financial governance | Linked startup credits and existing monthly budget verified in portal; actual inference charges and credit application pending |

The 519 tests belong to the target application, **not this documentation repository**. This lab does not claim production deployment, sustained parallel throughput, independent security certification or autonomous feature implementation.

## Documentation

| Document | Contents |
|---|---|
| [Setup runbook](docs/01-setup.md) | Resource creation, quota checks, deployment and OpenCode integration |
| [Orchestration and validation](docs/02-orchestration.md) | Test methodology, acceptance evidence and retry strategy |
| [Security and FinOps](docs/03-security-finops.md) | Authentication, data boundaries, billing and cleanup |
| [Engineering case study](docs/04-case-study.md) | Problem, decisions, results, lessons and CV wording |
| [References](docs/references.md) | Official documentation |
| [Provider example](examples/opencode.example.jsonc) | Sanitised OpenCode 2 configuration |
| [Acceptance prompts](prompts/acceptance.md) | Reusable read-only and orchestration test prompts |

## Skills demonstrated

Azure CLI and ARM resource provisioning · Microsoft Foundry model deployment · model quota and capacity management · OpenAI-compatible APIs · secure environment-variable authentication · autonomous coding agents · multi-agent delegation · Git/worktree inspection · acceptance testing · cloud security and FinOps.

All account identifiers, endpoint hostnames and credentials have been replaced with placeholders. No screenshots containing personal account information or raw project logs are published. The documentation is based on an observed lab transcript, not an independently reproduced experiment. See the case study for evidence limitations.
