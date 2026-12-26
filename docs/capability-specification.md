# Azure capability specification

This is a documentation pilot, not a released dependency or an approval of observed behavior.
It follows the advisory
[Platform documentation-driven development pilot](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md).
The Azure capability owners decide Azure behavior; the Platform owners decide shared runtime and
transport behavior. Schemas and source linked here remain authoritative for their machine-readable
contracts. This document does not change runtime behavior or add a CI gate.

## Coverage and review context

Reviewed against `main` at
[`9f645ddf4a55a1f8c846737307ac57e674b2bf8d`](https://github.com/ashergarland/agent-tool-server-azure/tree/9f645ddf4a55a1f8c846737307ac57e674b2bf8d),
with package version `0.3.0`. At review time, the only visible open PR was this issue's draft
(`#19`); no other open PR overlapped. Recheck the base and open work for any later behavior change.

Lifecycle records owner-approved intent; evidence records what the cited artifacts establish.
`unassigned` below means owner approval of the observed rule is not recorded. `partial` means local
source and focused tests provide evidence, but do not establish end-to-end behavior against Azure
or production configuration. Neither tests nor metadata establish supported intent or deployment
readiness. No rules below are proposed behavior changes.

| Public surface                                                                                                                    | Local rule                                                                |
| --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| HTTP health, readiness, version, OpenAPI, tools, metrics; HTTP MCP; stdio MCP                                                     | [AZURE-SURFACE-001](#azure-surface-001-transport-and-identity-boundaries) |
| `azure_list_subscriptions`, `azure_list_resource_groups`, `azure_search_resources`, `azure_get_resource`, `azure_run_graph_query` | [AZURE-INVENTORY-001](#azure-inventory-001-read-only-inventory)           |
| `azure_get_activity_log`, `azure_get_resource_metrics`, `azure_list_unhealthy_resources`                                          | [AZURE-DIAGNOSTICS-001](#azure-diagnostics-001-read-only-diagnostics)     |
| `azure_restart_virtual_machine`, `azure_start_virtual_machine`, `azure_restart_web_app`, `azure_tag_resource`                     | [AZURE-OPERATIONS-001](#azure-operations-001-guarded-resource-operations) |
| `azure_validate_bicep`, `azure_what_if_bicep`                                                                                     | [AZURE-BICEP-001](#azure-bicep-001-validate-and-preview)                  |
| `azure_deploy_bicep`, `azure_get_deployment`, `azure_list_deployment_operations`, `azure_rollback_deployment`                     | [AZURE-DEPLOY-001](#azure-deploy-001-apply-inspect-and-recover)           |

Tool input/output schemas are defined in
[`src/tools/definitions`](../src/tools/definitions/index.ts) and
[`src/tools/schemas.ts`](../src/tools/schemas.ts). Hosted configuration contracts are the
[base](../schemas/hosted-configuration.schema.json),
[read-only](../schemas/hosted-read-only-configuration.schema.json), and
[mutating](../schemas/hosted-mutating-configuration.schema.json) schemas; Azure-specific defaults
and production prerequisites are in [`src/config/index.ts`](../src/config/index.ts). This links
those contracts instead of restating their complete field definitions.

## AZURE-SURFACE-001: Transport and identity boundaries

**Owner:** Azure capability maintainers for composition; Agent Tool Platform maintainers for
shared transports and caller authentication. **Lifecycle:** unassigned. **Evidence:** partial.
**Revision:** repository `main` at the SHA above (`0.3.0`); shared runtime dependency
`@agent-tool-platform/runtime@0.3.0` as pinned in `package.json`.

**Scope and prerequisites:** The capability exports one registry of 18 tools. The public hosted
surfaces are HTTP/OpenAPI and stateless Streamable HTTP MCP; local stdio MCP is also exposed.
HTTP health/readiness/version/OpenAPI probes are unauthenticated; tool listing and invocation,
metrics, and `/mcp` require caller authentication. HTTP caller auth is configured through the
Platform contract (`api-key` or `entra-jwt`); stdio can run with caller auth disabled for a local
operator. Caller identity is not Azure identity: Azure requests use the server's ambient
credential chain and its configured operator or deployment identity. Never accept caller-supplied
Azure credentials as tool input.

**Observable results and effects:** `/health`, `/ready`, `/version` and `/openapi.json` return
service-level information; readiness is a probe, not proof that every tool or live deployment is
ready. Authenticated tools and both MCP transports expose the shared registry. `/metrics` returns
capability metrics. Invocation errors use Platform's error envelope; details and retryability are
bounded by the Platform contract.

**Failures and recovery:** Missing/invalid caller credentials reject protected HTTP requests.
Readiness failure is observable through `/ready`; investigate its component status and operator
configuration rather than inferring Azure deployability from metadata. For local stdio, correct
the local caller-auth setting and Azure credential context; the Azure allow-lists still apply.

**Acceptance examples (synthetic):**

| Input/context                                                | Expected observable result                                                                                                | Evidence                                                                                                                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /health` without auth                                   | Liveness route responds without caller auth.                                                                              | [`tests/integration/http.test.ts`](../tests/integration/http.test.ts)                                                                                            |
| `GET /tools` without credentials                             | Request is unauthorized; with configured valid auth it lists the shared catalogue.                                        | [`tests/integration/security.test.ts`](../tests/integration/security.test.ts), [`tests/integration/transports.test.ts`](../tests/integration/transports.test.ts) |
| Start local stdio with `AUTH_MODE=disabled`, then list tools | Caller auth is disabled locally; Azure authorization remains that of the local ambient identity and scoped configuration. | [README local stdio setup](../README.md#remote-mcp-and-coding-clients); actual Azure identity is unverified offline.                                             |

**Authority and evidence:** Local composition is [`src/capability.ts`](../src/capability.ts),
entry points are [`src/index.ts`](../src/index.ts) and [`src/stdio.ts`](../src/stdio.ts), and
the public route contract is summarized in the [README HTTP API](../README.md#http-api). Local
HTTP/transport/security tests cover route auth and registry parity. The Platform runtime owns the
shared route/auth implementation; the local tests do not establish its complete behavior or the
identity/RBAC state of any deployed service.

**Open gaps:** No live Entra/API-key verification, deployed identity inspection, actual Azure RBAC
check, end-to-end transport test against a hosted service, or owner lifecycle approval is claimed.
The authentication and transport contract is versioned outside this repository.

## AZURE-INVENTORY-001: Read-only inventory

**Owner:** Azure capability maintainers. **Lifecycle:** unassigned. **Evidence:** partial.
**Revision:** repository `main` at the SHA above (`0.3.0`).

**Scope and prerequisites:** These five read tools use the server's read/operator Azure identity,
not caller-supplied Azure credentials, and apply configured subscription and resource-group
allow-lists. `azure_list_subscriptions` takes no input; an empty configured subscription allow-list
does not narrow reads. `azure_search_resources`, `azure_run_graph_query`, and
`azure_list_resource_groups` use `subscriptionIds` or `subscriptionId`; search/query subscription
lists default to `[]` (all subscriptions the server is allowed to see), and page `limit` defaults
to `100`. Search takes optional group/type/location/name/tag filters and continuation token.
`azure_get_resource` takes a fully qualified resource ID. Raw Resource Graph query text is limited
to 8,000 characters and rejects mutating or external-data operators. See the linked schemas for
exact bounds and response shapes.

**Observable results and effects:** Tools list subscriptions with `readable`/`deployable` signals,
resource groups, filtered resource projections, a single resource, or read-only Resource Graph
rows. They do not change Azure. Resource Graph can lag ARM by minutes; a recently created resource
may not yet be searchable.

**Failures and recovery:** Out-of-scope subscriptions/resources are refused. Invalid raw query
input is rejected before the provider call. If a just-created resource is missing from search,
retry after indexing or use the deployment-status tool; do not infer failed deployment from stale
inventory.

**Acceptance examples (synthetic):**

| Input/context                                                                                          | Expected observable result                                                     | Evidence                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `azure_search_resources` with `{"subscriptionIds":[],"resourceType":"Microsoft.Web/sites","limit":10}` | Returns at most 10 matching projections within configured scope.               | [`tests/unit/inventory.test.ts`](../tests/unit/inventory.test.ts)                                                                                |
| `azure_run_graph_query` with a read-only `Resources \| summarize count() by type` query                | Returns rows and scope; pagination is available when supplied by the provider. | [`src/tools/definitions/inventory.ts`](../src/tools/definitions/inventory.ts), [`tests/unit/inventory.test.ts`](../tests/unit/inventory.test.ts) |
| Search a disallowed subscription or submit a mutating query                                            | Refuses the scope/query; no Azure write is attempted.                          | [`tests/unit/inventory.test.ts`](../tests/unit/inventory.test.ts)                                                                                |

**Authority and evidence:** Tool schemas/handlers:
[`src/tools/definitions/inventory.ts`](../src/tools/definitions/inventory.ts).
Scope rules: [`src/services/guardrails.ts`](../src/services/guardrails.ts). Focused local tests:
[`tests/unit/inventory.test.ts`](../tests/unit/inventory.test.ts) and
[`tests/unit/registry.test.ts`](../tests/unit/registry.test.ts); the tests use service/provider
seams, not a live Azure account.

**Open gaps:** No live Resource Graph freshness bound, Azure permission result, provider-specific
response behavior, or owner-approved lifecycle has been established here.

## AZURE-DIAGNOSTICS-001: Read-only diagnostics

**Owner:** Azure capability maintainers. **Lifecycle:** unassigned. **Evidence:** partial.
**Revision:** repository `main` at the SHA above (`0.3.0`).

**Scope and prerequisites:** `azure_get_activity_log` accepts a subscription and optional resource
group/resource ID; lookback defaults to 24 hours and is bounded to 1–168 hours, with at most 50
events by default. `azure_get_resource_metrics` accepts a resource ID and 1–10 metric names;
lookback defaults to 6 hours, interval to `PT5M`, and aggregation to `Average`. The unhealthy
resource query accepts subscription IDs (default `[]`), optional group, and a result limit
(default `100`). All use the read/operator identity and configured scope. Exact schemas remain
authoritative.

**Observable results and effects:** Returns activity-log events, metric time series, or resources
whose Resource Health state is not `Available`. These are reads and do not modify Azure.

**Failures and recovery:** Invalid time windows, empty metric-name lists, and out-of-scope IDs are
rejected. Missing provider data is not proof of health; check the corresponding Azure service and
retry a bounded query after correcting scope or metric names.

**Acceptance examples (synthetic):**

| Input/context                                                                                 | Expected observable result                                                                                           | Evidence                                                                                                                                                 |
| --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `azure_get_resource_metrics` with a synthetic resource ID and `metricNames:["CpuPercentage"]` | Returns a timespan and series using default 6-hour lookback, `PT5M`, and `Average` where the provider supplies data. | [`tests/unit/diagnostics.test.ts`](../tests/unit/diagnostics.test.ts)                                                                                    |
| `azure_get_activity_log` with `lookbackHours:0` or metrics with `metricNames:[]`              | Schema rejects the invalid time window or empty name list.                                                           | [`src/tools/definitions/diagnostics.ts`](../src/tools/definitions/diagnostics.ts), [`tests/unit/diagnostics.test.ts`](../tests/unit/diagnostics.test.ts) |
| Diagnostic request for an out-of-scope resource                                               | Refused by service scope checks without a provider read.                                                             | [`tests/unit/diagnostics.test.ts`](../tests/unit/diagnostics.test.ts)                                                                                    |

**Authority and evidence:** Inputs/results are defined in
[`src/tools/definitions/diagnostics.ts`](../src/tools/definitions/diagnostics.ts); service scope
and provider calls are in [`src/services/diagnostics.ts`](../src/services/diagnostics.ts).
[`tests/unit/diagnostics.test.ts`](../tests/unit/diagnostics.test.ts) exercises time conversion,
scope, empty metrics, unhealthy filtering and cancellation with provider seams.

**Open gaps:** No live Azure Monitor/Activity Log/Resource Health result or permission availability
is established. Azure-side propagation, metric retention and resource-specific support remain
provider/environment dependent.

## AZURE-OPERATIONS-001: Guarded resource operations

**Owner:** Azure capability maintainers. **Lifecycle:** unassigned. **Evidence:** partial.
**Revision:** repository `main` at the SHA above (`0.3.0`).

**Scope and prerequisites:** `azure_restart_virtual_machine`,
`azure_start_virtual_machine`, `azure_restart_web_app`, and `azure_tag_resource` use the operator
identity and configured allow-lists. The start/restart tools take a resource ID; tag additionally
takes a non-empty tag map. `dryRun` and `confirm` both default to `false`; an optional reason is
recorded when supplied. A dry run can report intent without executing the Azure operation.
Mutation execution requires `MUTATIONS_ENABLED=true`, the Platform mutation gate, a matching
resource type and explicit `confirm:true`. Azure RBAC independently must allow the specific action.
See the [custom role definitions](../infra/modules/custom-roles.bicep) and the [threat model](threat-model.md).

**Observable results and effects:** Results state action, resource ID, `performed`, `dryRun`, and a
message; tagging may include a refreshed resource. VM start may resume compute charges. VM or web
app restarts can interrupt workloads. Tagging merges supplied keys, overwriting same-name tags;
it does not remove tags. The operation role is limited to VM restart/start, web-site restart, and
tag write; it is not Contributor.

**Failures and recovery:** With mutations disabled or confirmation absent, no operation is
performed. Wrong resource type or disallowed scope is refused. Upstream errors and uncertain
long-running operation outcomes are surfaced/audited; inspect current resource and activity log
before deciding whether to retry a non-idempotent restart.

**Acceptance examples (synthetic):**

| Input/context                                                                                      | Expected observable result                                               | Evidence                                                            |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| Synthetic VM resource with `{"dryRun":true}`                                                       | Reports an unperformed dry run; provider mutation method is not called.  | [`tests/unit/operations.test.ts`](../tests/unit/operations.test.ts) |
| Synthetic VM with `confirm:false` and mutations enabled, or mutations disabled with `confirm:true` | Refuses mutation; a confirmation flag cannot bypass the enablement gate. | [`tests/unit/operations.test.ts`](../tests/unit/operations.test.ts) |
| `azure_tag_resource` with `{"tags":{"owner":"demo"},"confirm":true}` and gates/RBAC enabled        | Merges or overwrites the named tag and returns an operation result.      | [`tests/unit/operations.test.ts`](../tests/unit/operations.test.ts) |

**Authority and evidence:** Tool shapes and operation warnings are in
[`src/tools/definitions/operations.ts`](../src/tools/definitions/operations.ts); enforcement is in
[`src/services/operations.ts`](../src/services/operations.ts), the Platform mutation gate is
configured through the [hosted schema](../schemas/hosted-configuration.schema.json), and role
actions are described in [`infra/modules/custom-roles.bicep`](../infra/modules/custom-roles.bicep).
Focused [`tests/unit/operations.test.ts`](../tests/unit/operations.test.ts) exercises gates,
resource type checks, dry run, tags, cancellation and auditing. It uses a fake provider.

**Open gaps:** Tests do not establish human approval, actual role assignments, real Azure effects,
or recovery from every provider-side partial/uncertain result. “Confirm” records a caller-supplied
decision; it does not prove a human reviewed it.

## AZURE-BICEP-001: Validate and preview

**Owner:** Azure capability maintainers. **Lifecycle:** unassigned. **Evidence:** partial.
**Revision:** repository `main` at the SHA above (`0.3.0`).

**Scope and prerequisites:** `azure_validate_bicep` accepts a self-contained virtual bundle:
relative `mainFile` and file paths/content, with template parameters available only in the later
preview/apply flow. It defaults no external module access on. The validator compiles and inspects
locally without contacting Azure and remains available when deployments or mutations are disabled.
`azure_what_if_bicep` takes the same bundle, optional parameter map (default `{}`), and a scope;
it calls ARM using the separate deployment identity and requires deployment enablement, usable
compiler/configuration, allowed scope and read permission, but not mutation enablement. Its scope
is one of resource group, subscription, management group or tenant, subject to allow-list and
configuration. Exact bundle limits and fields are defined by the
[tool schemas](../src/tools/definitions/bicep.ts) and
[configuration](../src/config/index.ts).

**Observable results and effects:** Validation returns diagnostics, source/template hashes, target
scope/resource types, parameters and warnings; it never submits a deployment. What-if returns a
bounded change summary, deletions and unsupported changes, and a confirmation hash bound to source,
parameters, scope, mode and the preview. Neither tool applies resource changes.

**Limitations, failures and recovery:** Unsafe paths, caller-provided `bicepconfig.json`, invalid
or oversized bundles, unsupported extensions, unresolvable local file loads, disallowed template
constructs/scopes and unapproved remote module use are refused. ARM what-if is a prediction, not a
guarantee; unsupported results remain visible and live state may change after preview. Fix source
or scope and validate/preview again; do not interpret a failed preview as an empty change set.

**Acceptance examples (synthetic):**

| Input/context                                                                                                                                                                                                                                              | Expected observable result                                                                     | Evidence                                                                                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Bundle `{mainFile:"main.bicep",files:[{path:"main.bicep",content:"param location string\nresource demo 'Microsoft.Storage/storageAccounts@2023-01-01' = { name: 'demostorage001' location: location kind: 'StorageV2' sku: { name: 'Standard_LRS' } }"}]}` | Validation uses the local compiler seam and reports a valid template; no Azure call occurs.    | [`tests/integration/bicep-tools.test.ts`](../tests/integration/bicep-tools.test.ts)                                                                                |
| Bundle file path `../outside.bicep` or default-disabled external module                                                                                                                                                                                    | Rejected before deployment; invalid path does not write outside the isolated bundle directory. | [`tests/integration/security.test.ts`](../tests/integration/security.test.ts), [`tests/integration/bicep-tools.test.ts`](../tests/integration/bicep-tools.test.ts) |
| Allowed synthetic scope and a valid bundle passed to what-if                                                                                                                                                                                               | Returns a preview and hash; an ARM error is surfaced rather than represented as no changes.    | [`tests/unit/deployments.test.ts`](../tests/unit/deployments.test.ts)                                                                                              |

**Authority and evidence:** Tool schemas and results:
[`src/tools/definitions/bicep.ts`](../src/tools/definitions/bicep.ts). Bundle and compiled-template
constraints: [`src/bicep`](../src/bicep/index.ts), [`src/services/deployments.ts`](../src/services/deployments.ts),
and [threat model](threat-model.md). Tests include local compiler/process adapters and fake ARM;
they do not run a live Bicep restore or Azure what-if.

**Open gaps:** No live compiler execution, OCI registry access, ARM what-if, exact deployed Bicep
binary or provider scope/permission is verified by these examples. What-if cannot establish a
future deployment outcome.

## AZURE-DEPLOY-001: Apply, inspect and recover

**Owner:** Azure capability maintainers. **Lifecycle:** unassigned. **Evidence:** partial.
**Revision:** repository `main` at the SHA above (`0.3.0`).

**Scope and prerequisites:** `azure_deploy_bicep` takes bundle, parameters (default `{}`), scope,
an unexpired `confirmationHash`, `confirm` (default `false`) and a required reason. The server
recompiles and checks that the current source, parameters, scope and mode match the preview, and
that the preview belongs to the caller. Actual deployment and rollback execution require both
`DEPLOYMENTS_ENABLED=true` and the independent Platform mutation gate
`MUTATIONS_ENABLED=true`, plus `confirm:true`, an unexpired matching confirmation hash, and a
non-blank reason when starting the operation. They also require a separate deployment identity
with ARM deployment and template-specific resource permissions, scope allow-listing, and production
prerequisites. Production config requires explicit distinct operator/deployment identities, a
checksum-pinned compiler, Azure Table record/lock storage and an explicit deployment scope
allow-list. The custom deployment role can create/read/preview ARM deployments; it does not grant
writes for resources declared by the template. Incremental mode is used; Complete mode is not used.

`azure_get_deployment` reads status, errors and sanitized outputs by record ID or explicit scope
and deployment name. `azure_list_deployment_operations` returns bounded paginated per-resource
operation status. Both inspection tools require deployments enabled, but not mutations enabled.
`azure_rollback_deployment` only targets a previous successful record. With `confirm:false` or no
confirmation hash, it takes the preview path and produces a fresh preview/hash without mutation
enablement; it still requires deployments enabled and any secure parameters to be supplied again.
With both `confirm:true` and a matching rollback-preview hash, it takes the execution path subject
to both gates and the reason requirement. Read the
[configuration schema](../schemas/hosted-configuration.schema.json),
[deployment guide](deployment.md), and [threat model](threat-model.md) for prerequisites and
operator procedures.

**Observable results and effects:** Deploy starts an ARM operation and returns its record/deployment
identity and initial status; poll `azure_get_deployment` and use operation listing for detail.
Records and scope locks support reconciliation and serialization. Secure parameters are not
stored; sensitive outputs are redacted. “Rollback” is a newly previewed forward redeployment of a
stored template and parameters, not an undo: it cannot restore deleted resources or reverse data
plane or out-of-band changes.

**Failures and recovery:** Disabled deployment or mutation execution, missing
confirmation/reason, changed source or parameters, expired/wrong-principal preview, disallowed
scope, missing resource permissions or stale compiler/configuration refuse or fail the operation.
After an uncertain ARM submission, inspect the deterministic deployment name/status and deployment
record before retrying; the service reconciles an admitted submission rather than assuming it
failed. On terminal failure, use
deployment error/operation details to diagnose; correct the issue and run a new preview and
confirmation. Rollback requires a stored successful record and a fresh approval, and does not
restore lost state.

**Acceptance examples (synthetic):**

| Input/context                                                                                                                                                                   | Expected observable result                                                                                                                      | Evidence                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| With both gates enabled, preview `{mainFile:"main.bicep",...}` at a permitted synthetic scope, then submit identical input with the returned hash, `confirm:true`, and a reason | Fake provider accepts an Incremental deployment; status can be queried by returned record ID.                                                   | [`tests/unit/deployments.test.ts`](../tests/unit/deployments.test.ts), [`tests/integration/bicep-tools.test.ts`](../tests/integration/bicep-tools.test.ts)                                                                           |
| `DEPLOYMENTS_ENABLED=true`, `MUTATIONS_ENABLED=false`, and a deploy request with `confirm:true`, a reason and a syntactically valid hash                                        | Deployment is rejected as `forbidden`; the mutation gate applies independently of deployment enablement.                                        | [`tests/integration/security.test.ts`](../tests/integration/security.test.ts); the test uses a synthetic hash, not a real preview.                                                                                                   |
| Change source or parameters after preview, or submit `confirm:false`                                                                                                            | Rejected; no mismatching plan is submitted.                                                                                                     | [`tests/unit/deployments.test.ts`](../tests/unit/deployments.test.ts), [`tests/integration/bicep-tools.test.ts`](../tests/integration/bicep-tools.test.ts)                                                                           |
| Roll back a previously successful fake record without confirmation, with deployments enabled                                                                                    | Returns a fresh rollback preview; starting the redeployment requires both gates, a matching hash, explicit confirmation and a non-blank reason. | [`tests/unit/deployments.test.ts`](../tests/unit/deployments.test.ts), [`tests/integration/bicep-tools.test.ts`](../tests/integration/bicep-tools.test.ts). Preview with mutations disabled is source-observed, not directly tested. |
| `DEPLOYMENTS_ENABLED=true`, `MUTATIONS_ENABLED=false`, and a confirmed rollback with a matching rollback-preview hash                                                           | Execution is rejected by the mutation gate; no rollback deployment is started.                                                                  | Source-observed in [`src/services/deployments.ts`](../src/services/deployments.ts) and [`src/services/guardrails.ts`](../src/services/guardrails.ts); this specific rollback case is not directly tested.                            |
| Attempt rollback for an unsuccessful record or omit secure parameters that must be resupplied                                                                                   | Refused; secure values are not recovered from stored records.                                                                                   | [`tests/unit/deployments.test.ts`](../tests/unit/deployments.test.ts)                                                                                                                                                                |

**Authority and evidence:** Deploy/inspect/rollback schemas and behavior are in
[`src/tools/definitions/bicep.ts`](../src/tools/definitions/bicep.ts) and
[`src/services/deployments.ts`](../src/services/deployments.ts); persistence/locking ports and
implementations are in [`src/deployments`](../src/deployments/records.ts). ARM action requirements
are described in [`src/provider/permissions.ts`](../src/provider/permissions.ts), custom role
templates in [`infra/modules/custom-roles.bicep`](../infra/modules/custom-roles.bicep), and
operator deployment/recovery procedures in [`docs/deployment.md`](deployment.md). Extensive
service and integration tests use fake stores/providers; they are not live deployment evidence.
Release procedures and public image publication are separate; see
[`docs/releasing.md`](releasing.md).

**Open gaps and unresolved decisions:** No deployment to Azure, rollback, recovery drill, record
store availability, identity separation, RBAC assignment or real output redaction in a live
environment is established. Tests do not establish human preview review. Resource write permission
is determined by roles assigned by the operator, outside the code and tests. Capability maintainers
have not recorded lifecycle approval for these observations. What-if and deployment inspection
with mutations disabled are source-observed; those exact configurations are not directly tested.

## Metadata, catalogs and registries

[`capability-profiles.json`](../capability-profiles.json) and [`server.json`](../server.json)
describe locally validated capability/profile and server/package metadata. Local profile
conformance or metadata validation is not a direct submission to the standalone
[source catalog](https://github.com/ashergarland/agent-tool-server-registry/blob/6fa7d51c1b4186688255905ac7ad3f08c0f377fa/CONTRIBUTING.md),
nor does it establish acceptance into the Platform Registry. The source catalog is intentionally
limited to discovery/lifecycle facts; tool contracts, permissions and deployment details remain
owned here. No legacy metadata wrapper is a catalog submission.

## Documentation-change verification record

- Base reviewed: `main` at `9f645ddf4a55a1f8c846737307ac57e674b2bf8d`.
- Visible overlap: no other open PR at review time; this draft is issue #18's only visible open PR.
- Scope: Markdown contributor guidance and documentation only; no runtime, schemas, workflows,
  metadata, fixtures, configuration, deployment or release artifacts changed.
- Passed offline checks: local Markdown links and heading anchors; whitespace, LF endings and final
  newline validation; `git diff --check`; and secret scanning of all changed files.
- Formatting: `npm run format:check` was attempted but could not run because `prettier` is not
  installed in this checkout (`sh: 1: prettier: not found`). No dependency installation was
  attempted. Runtime tests and builds were not run for this documentation-only change.
- No Azure provider, credential, external environment, deployment, release or rollback was used.
- Unverified: all live provider, identity, RBAC, readiness, deployment and rollback outcomes noted
  above.
- Existing scheduled CI baseline on the reviewed main commit: [run 50793989054](https://github.com/ashergarland/agent-tool-server-azure/actions/runs/50793989054)
  failed the historical secret scan and production dependency audit; the latter reports production
  dependency advisories. Other jobs in that run, including capability quality gates and deployment
  contract, succeeded. These unrelated baseline failures are not changed by this documentation work.
