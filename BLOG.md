# Standing up a private-network Azure AI Foundry lab in one Bicep deployment

*A walkthrough of the [`Foundryprivate`](https://github.com/sharmasup85/Foundryprivate) sample — a hub-spoke, firewall-fronted, fully-private AI Foundry environment that deploys end-to-end with a single `az deployment sub create`.*

---

## Why this sample exists

Most Azure AI Foundry quickstarts give you a working account in minutes — but they put it on the public internet. Once you try to put Foundry behind a corporate network, you very quickly need to assemble:

- A hub-spoke VNet with an Azure Firewall and Bastion
- A jumpbox to reach private endpoints
- Private DNS zones for every Foundry sub-service (cognitiveservices, openai, aml, blob, cosmos, search)
- A Foundry account, project, and **two capability hosts** (account-level + project-level) wired to Storage, Cosmos, and AI Search over private endpoints
- Diagnostic settings on every resource that supports them, fanning out to a single Log Analytics workspace

The [Microsoft Foundry sample #19 — *private-network-agents-tools-setup*](https://github.com/microsoft-foundry/foundry-samples/tree/main/infrastructure/infrastructure-setup-bicep/19-private-network-agents-tools-setup) covers the Foundry core. The Terraform predecessor [`nthewara/foundry`](https://github.com/nthewara/foundry) covers the surrounding networking + ops topology. **`Foundryprivate` is the merge of the two, in pure Bicep, with no `modules/` subfolder so diffs against the upstream sample stay readable.**

## What the deployment gives you

A single subscription-scoped Bicep deployment produces 53 resources across the following building blocks:

**Networking (hub-spoke)**
- `fbicep-vnet-hub` (10.100.0.0/23) and `fbicep-vnet-aiapp` (10.100.2.0/23), peered bidirectionally
- Per-VNet subnets for Firewall, Bastion, the jumpbox, private endpoints, and the agent runtime
- UDRs default-routing through the Azure Firewall private IP

**Edge + jump host**
- `fbicep-azfw-*` — Azure Firewall Basic SKU with the required management subnet and two PIPs
- `fbicep-bastion-*` — Bastion **Developer SKU** (no public IP, no NSG choreography)
- `fbicep-winvm1` — Windows Server 2022 Hotpatch jumpbox; the admin password is pulled from Key Vault using `az.getSecret()` inside `main.bicep` so it never lands in a parameter file

**AI Foundry**
- `aiservices*` — Cognitive Services AI Foundry account with private endpoints on every sub-service
- A Foundry project (`aiservices*/project`)
- An **account-level** capability host (`@aml_aiagentservice`)
- A **project-level** capability host (`caphostproj`) wired to Storage (thread storage), Cosmos (vector storage), and AI Search

**Data plane** — Storage, Cosmos DB (SQL API), and AI Search, each fronted by a private endpoint and granted both control- and data-plane RBAC.

**Private DNS** — six zones (blob, cosmos, search, cognitiveservices, openai, aml) linked to both VNets.

**Diagnostics** — every supported resource sends `allLogs` + metrics to a single Log Analytics workspace.

## The interesting engineering bits

### 1. A flat module layout

There is no `modules/` folder. Every module sits at the repo root next to `main.bicep`. The reason is purely practical: this sample tracks an upstream Microsoft sample closely, and a flat layout makes a `diff` against that upstream readable line-by-line. If you fork this for a customer engagement, you can pull upstream changes without fighting path rewrites.

### 2. Two-pass networking for UDRs

Azure Firewall's private IP isn't known until the firewall is deployed, but the UDRs that route through it must exist on subnets that the firewall itself sits in front of. `main.bicep` solves this by calling `networking.bicep` twice — first to create the VNets/subnets, then a second time after the firewall exists to attach the UDRs with the real next-hop IP. No outputs juggling, no separate stack.

### 3. Key Vault secret pulled at compile time, not runtime

The jumpbox admin password lives in an existing Key Vault. `main.bicep` references it via `az.getSecret(subscriptionId, rg, vaultName, secretName)` inside a `param … = { … }` block, so ARM resolves it at deployment-submit time and the secret never appears in the parameter file or the deployment history.

### 4. Capability hosts deployed natively in Bicep

Earlier Foundry samples relied on a `createCapHost.sh` post-deploy script because the capability-host resource type wasn't first-class in Bicep. This repo deploys both the account-level and project-level capability hosts directly in Bicep — `scripts/createCapHost.sh` is kept only as a defensive fallback.

### 5. Diagnostics that survived four iterations

The most instructive part of the build was actually the **diagnostics module**. The first deploy surfaced four real-world ARM gotchas, each of which is worth knowing if you ever wire `Microsoft.Insights/diagnosticSettings` across a mixed resource set:

| # | Issue | Fix |
|---|---|---|
| 1 | VM `patchMode: 'AutomaticByOS'` rejected on a Hotpatch-compatible image | Switched to `AutomaticByPlatform` |
| 2 | Passed the RG **name** instead of the **resource ID** to the AI Search diag target | Used the `resourceId(...)` helper |
| 3 | `expressionEvaluationOptions.scope='inner'` + a `scope: '[parameters(...)]'` string on `diagnosticSettings` caused ARM to treat the literal string as a namespace | Removed the inner-scope evaluation and passed the parent's full `.id` |
| 4 | Storage `categoryGroup: 'allLogs'` isn't valid at the account level (it's metrics-only there; logs are emitted by the blob/file/queue/table sub-services) | Added a `skipLogs` flag on the diag target so the orchestrator can opt out per-resource |

After those four fixes, the fourth iteration deployed cleanly in **5 minutes 4 seconds**.

## Deploying it

```bash
# one-time: copy the example, fill in subscriptionId / region / prefix / KV ref
cp main.bicepparam.example main.bicepparam
# ...edit main.bicepparam...

az deployment sub create \
  --name foundrybicep-deploy-$(date +%Y%m%d-%H%M%S) \
  --location australiaeast \
  --template-file main.bicep \
  --parameters main.bicepparam
```

Teardown is a single `az group delete`.

> **One operational footnote.** `main.bicepparam.example` stamps `SecurityControl=Ignore` on the resource group and the storage account. That tag bypasses a tenant policy that otherwise flips `publicNetworkAccess` off on storage accounts and breaks the capability-host wire-up during deploy. The tag-based bypass **expires after 7 days** — for long-lived labs, re-apply the tag on a schedule or harden the templates to tolerate the flip.

## What's in the repo

- `main.bicep` — subscription-scoped orchestrator
- `networking.bicep`, `firewall.bicep`, `bastion.bicep`, `vm.bicep` — the hub-spoke + edge
- `foundry.bicep`, `foundry-dependencies.bicep`, `foundry-identity.bicep`, `foundry-private-endpoints.bicep`, `foundry-roles.bicep`, `foundry-capability-host.bicep`, `project.bicep`, `add-project.bicep` — Foundry core
- `diagnostics.bicep`, `dns.bicep` — cross-cutting
- `tool-servers/` — sample tool back-ends (A2A, OpenAPI, MCP-HTTP, Azure Functions calculator) the agents can call
- `tests/` — Python integration tests against the deployed Foundry project
- `dashboards/` — Azure Monitor workbook + portal dashboard for the lab
- `PLAN.md` and `SECURITY_REVIEW.md` — full build history and a security pass over the templates

## Who this is for

If you're standing up Azure AI Foundry for a regulated customer, an internal platform team, or just a realistic POC where "private endpoints only" is non-negotiable, this repo is meant to be the **shortest path from zero to a working, observable, fully-private Foundry environment** — with the rough edges (capability hosts, UDR ordering, diagnostic-setting quirks, the storage tag policy) already filed down.

PRs and issues welcome.
