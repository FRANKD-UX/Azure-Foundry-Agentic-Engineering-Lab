# 01 — Reproduce the setup

## Prerequisites

- Active Azure subscription, permission to create a Foundry resource in a designated resource group (Contributor or Owner at the appropriate scope).
- Azure CLI 2.80.0 or later for the documented Foundry quickstart; review current CLI help before creating resources.
- Ubuntu, Zsh, Git, Node.js and npm.
- Model access, sufficient quota and explicit approval of inference prices and billing terms.
- A non-sensitive test repository and a separate, authorised engineering workspace.

The lab used East US, but available models and quota vary. Global Standard may process requests in other supported geographies; check residency requirements first. Do not copy these examples into production without a security review.

## 1. Verify subscription and resource group

Authenticate locally with `az login`, or use Azure Cloud Shell for cloud provisioning. Choose the intended subscription; do not publish its ID.

```bash
az account show --query '{Name:name,State:state}' -o table
az account set --subscription '<your-subscription-id-or-name>'
export RG='rg-ai-lab'
export REGION='eastus'
# Choose a globally unique valid name; this is an example, not a reserved name.
export FOUNDRY_NAME='your-unique-foundry-name'
az group show -n "$RG" --query '{Name:name,Location:location}' -o table
```

If the group does not exist, review its intended scope and create it using `az group create -n "$RG" -l "$REGION"`. Use a dedicated lab resource group to simplify cleanup.

## 2. Provision Foundry

This command creates a billable Azure resource; review the subscription and settings before running it. It does not deploy a model.

```bash
az cognitiveservices account create \
  -n "$FOUNDRY_NAME" -g "$RG" --kind AIServices \
  --sku S0 -l "$REGION" --custom-domain "$FOUNDRY_NAME" \
  --assign-identity --allow-project-management true
```

Verify the actual provisioning state rather than relying on portal validation:

```bash
az cognitiveservices account show -n "$FOUNDRY_NAME" -g "$RG" \
  --query '{State:properties.provisioningState,PublicNetwork:properties.publicNetworkAccess,Kind:kind}' -o table
```

Expected success: `Succeeded`. The lab used a public endpoint authenticated with an API key, system-assigned identity and Microsoft-managed encryption defaults. No hosted agent networking or extra data services were needed for local inference. For a hosted Foundry project, the official quickstart also documents creating the project child resource; follow that step if the portal or workflow requires it.

### Provisioning incident: CustomDomainInUse

The portal wizard failed to create the initial account. Read-only checks of resource group deployments and Activity Log did not establish a current creation record. The direct CLI attempt returned `CustomDomainInUse`. The custom subdomain may already be assigned elsewhere or retained after deletion; absence from one subscription is not proof of availability. Selecting a different unique name resolved the provisioning error. Do not purge an existing resource unless its ownership and deletion authorisation have been verified.

```bash
az deployment group list -g "$RG" -o table
az monitor activity-log list -g "$RG" --offset 2h -o table
```

Activity log filters can omit relevant operations. A successful validation event is not proof of creation.

## 3. Discover models and quota

```bash
az cognitiveservices account list-models -n "$FOUNDRY_NAME" -g "$RG" \
  --query "[].{Model:name,Version:version}" -o table
az cognitiveservices usage list -l "$REGION" \
  --query '[].{Quota:name.value,Used:currentValue,Limit:limit}' -o table
```

Catalog availability is not deployment authorisation. In the lab, listed GPT model entries returned zero quota; DeepSeek V4 Pro showed deployable Global Standard capacity. Check quota at model, deployment-type and applicable subscription scope, including shared global pools. Request an increase through Foundry quota management if required. Credits do not grant quota by themselves.

## 4. Deploy and test the model

In [Microsoft Foundry](https://ai.azure.com), open your resource/project and the model catalog. Select DeepSeek V4 Pro, the offering sold directly by Azure when available and eligible for your billing arrangement. Confirm deployment terms, rate and policy; select **Global Standard**, a supported model version and an appropriate throughput limit. The lab initially used 250,000 TPM and DefaultV2 guardrails. A later edit raised configured throughput to 1,000,000 TPM. Do not assume those limits are available to every subscription.

Use the playground with a synthetic, non-confidential prompt. Confirm the endpoint, exact deployment name and supported API format through the generated code sample. The lab exposed OpenAI Chat Completions (`chat.completions.create`), with an endpoint of the form `https://<resource>.services.ai.azure.com/openai/v1`. That does not establish Responses API compatibility. Model deployment and inference may incur charges.

A successful response only verifies inference. The example C# output contained a compile-time error (catching `TaskCanceledException` after its superclass `OperationCanceledException`), failed to dispose response objects and omitted the cancellation token during content reading. Compile and test generated code before accepting it.

## 5. Install OpenCode 2 locally

Run on Ubuntu, not Cloud Shell. Check the official installation documentation and inspect package metadata before installation. The observed version was 2.4.2; this repository has not installed or audited the package itself.

```bash
npm view @opencode/cli@2.4.2 version repository.url dist.integrity
npm install -g @opencode/cli@2.4.2
opencode --version
```

Back up any existing `~/.config/opencode/opencode.jsonc` and merge, rather than overwrite, the provider configuration in [the example](../examples/opencode.example.jsonc). Replace `YOUR-FOUNDRY-RESOURCE` and the deployment name with values from the generated Foundry client sample. The example follows the OpenCode 2 provider format observed in the lab and documented custom-provider pattern; it is not a tested universal installer.

Use a session-scoped environment variable for authentication. In Zsh:

```zsh
read -rs 'FOUNDRY_API_KEY?Enter Azure API key: '
export FOUNDRY_API_KEY
printf '\n'
opencode
```

Select the configured model using the model picker (`/models` in the tested session). Never commit a real API key, print it, or share it with a chatbot. An environment variable limits persistent exposure but is inherited by child processes; constrain tool execution and avoid untrusted scripts. Prefer supported short-lived identity authentication for production where practical. After exiting the client: `unset FOUNDRY_API_KEY`.

Run the [acceptance prompts](../prompts/acceptance.md) in a non-sensitive repository. Verify actual commands, outputs and worktree status independently. See [orchestration](02-orchestration.md) and [cost controls](03-security-finops.md).
