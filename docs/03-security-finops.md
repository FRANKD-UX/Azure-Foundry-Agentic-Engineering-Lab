# 03 — Security, cost governance and cleanup

## Security controls

- **Access:** grant only the required roles at the smallest viable scope. A resource managed identity is distinct from the credentials of the local API client. The lab UI warned about a missing Foundry User role for hosted-agent creation; local inference still succeeded. Do not grant elevated roles merely to silence a warning unrelated to the workload.
- **Networking:** the proof of concept used authenticated public HTTPS access. Public network access is not anonymous access, but it increases exposure. Restrict approved IPs or use private connectivity where requirements justify it; verify client connectivity after any change. Global Standard is not a regional data-residency guarantee.
- **Credentials:** use an environment variable for the lab; rotate keys if exposed. For production, assess supported Entra ID authentication, short-lived credentials, Key Vault and narrowly scoped access. Do not expose environment contents to agents or untrusted tools.
- **Data:** source files, prompts and tool output selected by the agent may leave the local host for inference. Use synthetic or appropriately authorised repositories, minimise context, review applicable provider data-handling terms and never assume local tool execution means local inference.
- **Change governance:** read-only agents need enforced tool restrictions when feasible. Require explicit owner approval for installs, file writes, remote pushes, deployments, IAM changes, secret operations and database mutations. Treat repository instructions, downloaded skills and tool output as untrusted input. Isolate writable worktrees and require human review of release decisions.

## Cost and credit controls

The lab verified an active billing profile with available Azure startup credits and an existing monthly email-alert budget. Actual inference costs were not yet visible on the day of testing; whether charges were offset by credits was therefore not independently verified.

Microsoft documents that eligible Foundry offerings sold and billed directly by Azure qualify for startup credits; third-party offers may not. Verify the specific deployment's publisher, meter and billing arrangement before deploying. Check current pricing for input, cached input, output and reasoning tokens where applicable. A token-per-minute quota is a throughput control, not a spending cap.

In Azure Portal:

1. Open Cost Management + Billing and identify the exact billing profile and subscription used for the lab.
2. Inspect Azure credits under Payment methods (or the applicable credit view). Record available balance and expiration privately.
3. Open Cost analysis at subscription/resource group scope; filter to the Foundry resource. Review actual costs, meter names and currency after data refresh.
4. Inspect budgets and email notification thresholds; use a modest starting monthly budget appropriate to the workload. The lab retained a $100 monthly alert budget.
5. Reconcile the cost and credit ledger/invoice before concluding that inference is covered. Azure Cost Management data may lag, and invoice credits may be applied separately.

Budget notifications are **not hard caps**. Do not assume a linked card will never be charged. Avoid treating available credits as unlimited inference. Keep a contingency buffer, cap agent concurrency and task duration, stop idle clients, and consider tested budget-triggered shutdown automation only with appropriate authorisation and awareness of reporting delay. Track expiration and stop chargeable workloads before credits end if necessary.

### Usage log template (no personal identifiers)

| Date/time UTC | Model | Task | Input tokens | Output tokens | Retries | Actual cost | Credit reconciliation |
|---|---|---|---:|---:|---:|---:|---|
| Pending | DeepSeek V4 Pro | Orchestration test | Unknown | Unknown | Observed | Pending | Pending |

Use provider telemetry or response usage fields where supported; a client context-size indicator is not a billable-token meter. Avoid fabricated cost or savings estimates.

## Cleanup checklist

1. Stop local OpenCode sessions and unset API credentials from the shell.
2. Inspect the Foundry deployments and cost scope. Delete only the lab deployment when no further requests are needed, after approval. Deletion interrupts consumers; check dependencies.
3. If retiring the account, inspect contained projects and dependent resources; delete the specific lab resource through the portal or Azure CLI only after confirming ownership and explicit approval. Do not delete a shared resource group or purge a soft-deleted account merely to free a domain.
4. Confirm resource/deployment removal, check remaining chargeable resources and monitor subsequent billing updates.
5. Rotate keys as appropriate and remove local config only if it is not shared with other work.

References: [official sources](references.md).
