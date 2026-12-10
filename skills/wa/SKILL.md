---
name: wa
description: Operate, monitor, diagnose, and recover Workload Automation workloads, and design and edit their definitions, using the Workload Automation MCP tools. Use when querying jobs, job streams, workstations, or resources in the plan, troubleshooting failed or stuck jobs, reading job logs or JSON context, performing recovery actions (rerun, cancel, kill, confirm, release dependencies, adjust priorities), managing workstation limits and fences, submitting jobs, job streams, or catalog services, and when querying, creating, patching, replacing, or deleting definitions (folders, calendars, job definitions, job streams, workstations, resources, variable tables, credentials, ...) or looking up definition, query, and plugin JSON schemas.
license: Apache-2.0
---

# Workload Automation Tools Skill

This skill guides the use of the HCL/IBM Workload Automation MCP server. Its tools act on two areas:

| | **Plan tools** | **Definition tools** |
| :--- | :--- | :--- |
| Purpose | Monitor, diagnose, recover | Author and edit definitions |
| Works on | **The plan**: what is running or has run (jobs and job streams in plan, workstations, resources, job logs and context) | **Definitions**: the model that is stored and will be scheduled |
| Typical asks | "Why did this job ABEND?", "rerun it", "release its dependencies", "raise the workstation limit" | "Create a calendar", "change the description of these job definitions", "what fields does a workstation have?" |
| Tools | `query_*_in_plan`, `get_*_in_plan_by_id`, `get_task_log`, `get_task_json_context`, `query_task_history_runs`, `rerun_*`, `cancel_*`, `submit_*`, `get_query_object_schema`, ... | `query_definitions`, `get_definition`, `create_definition`, `replace_definition`, `patch_definition`, `delete_definition`, `get_definition_type_schema`, `get_plugin_schema`, `list_plugins`, `convert` |

**Terminology:** always talk about *jobs* and *job streams*. Tool names and some parameters use *task* (job) and *workflow* (job stream), e.g. `query_tasks_in_plan`, `workflowId`; this is naming only.

**Plan vs definitions**
- A definition change does **not** affect the plan until the plan is next extended (FINAL job stream / JnextPlan). Work already in the plan keeps the old definition. To act on plan instances (cancel, rerun, reprioritise), use the plan tools.
- Diagnose a failure with the plan tools, then fix its cause in the definition: find the failing parameter in a run's log or context, then patch the job definition.
- Do not use `query_definitions` to look for run status, and do not use plan tools to edit definitions.

---

## Core Operational Mandates

1. **Verify State First:** Query the current object (plan status, or `get_definition`) before proposing or executing any change, and show the user what will change.
2. **Confirm Mutating Actions:** Never run a mutating tool (rerun, cancel, kill, confirm, priority, limit/fence, resource quantity, workstation online/offline, submissions, create/replace/patch/delete definition) without user confirmation. Explain the rationale and impact first. `delete_definition` always needs explicit approval and a stated key.
3. **Check the Schema, Don't Guess Fields:** Use `get_query_object_schema` for OQL field paths, and `get_definition_type_schema` (plus `get_plugin_schema` for job types) before composing a payload. Unknown properties are **rejected**, not ignored.
4. **Keys Over IDs:** Show users human-readable keys (e.g. `/MASTER#/PAYROLL/DAILY.PROCESS`). Use UUIDs only where tools require them, taken from query results.
5. **Prefer the Smallest Write:** `patch_definition` for property changes, `replace_definition` only for a full rewrite.
6. **Protect Sensitive Data:** Never display decrypted passwords, token hashes (e.g. `{aes}...`), or credentials from tool payloads. Never invent credentials; use placeholders and ask the user to supply real values through their own channel.
7. **Report Faithfully:** State exactly what was changed or failed; never claim a write succeeded without the tool result.
8. **Clear Formatting:** Summarize the situation in 1–2 sentences, use Markdown tables for status summaries and before/after comparisons, and end with clear, actionable recommendations.

---

## Detailed References

- **Key Filters and OQL:** [references/keys-and-oql.md](references/keys-and-oql.md) — wildcards (`@`, `?`), default key filters, partial-key rules, OQL syntax, query object types, paging.
- **Plan Tool Inventory:** [references/plan-tools.md](references/plan-tools.md) — read-only vs mutating plan tools and their parameters.
- **Definition Tool Inventory:** [references/definition-tools.md](references/definition-tools.md) — definition, schema, and plugin tools; payload rules.
- **Plan Troubleshooting:** [references/plan-troubleshooting.md](references/plan-troubleshooting.md) — triage for ABEND/FAIL jobs, stuck jobs, and the recovery decision matrix.
- **Definition Procedures:** [references/definition-procedures.md](references/definition-procedures.md) — create, patch, replace, delete procedures and common definition tool errors.

---

## Quick Tool Matrix

| Scenario / Intent | Recommended Tool(s) | Mode |
| :--- | :--- | :--- |
| Search jobs in plan | `query_tasks_in_plan` (`taskKeyFilter`, `statusFilter`, `oqlFilter`) | Read-Only |
| Inspect a job in plan | `get_task_in_plan_by_id` | Read-Only |
| View job run output | `get_task_log` (`runId`, `fromBottom: true` for long logs) | Read-Only |
| Inspect job run JSON context | `get_task_json_context` (`taskRunId`) | Read-Only |
| Check job operator instructions | `get_operator_instructions` (`taskId`) | Read-Only |
| Analyze past job runs | `query_task_history_runs` | Read-Only |
| Search job streams in plan | `query_workflows_in_plan`, `get_workflow_in_plan_by_id` | Read-Only |
| Search workstations | `query_workstations_in_plan`, `get_workstation_in_plan_by_id` | Read-Only |
| Check resources and quantities | `query_resources_in_plan`, `get_resource_in_plan_by_id` | Read-Only |
| Learn OQL fields of a plan object | `get_query_object_schema` (`objectType`) | Read-Only |
| Convert times | `convert_to_instant`, `convert_to_local_date_time` | Read-Only |
| Rerun a job | `rerun_task_in_plan_by_run_id` (latest run only) | **Mutating** |
| Cancel job / job stream | `cancel_task_in_plan_by_id`, `cancel_workflow_in_plan_by_id` (prefer `pending: true`) | **Mutating** |
| Kill a running job | `kill_task_in_plan_by_id` | **Mutating** |
| Confirm a job SUCC / ABEND | `confirm_task_in_plan_by_id` | **Mutating** |
| Release dependencies | `release_all_task_in_plan_dependencies_by_id`, `release_all_workflow_in_plan_dependencies_by_id` | **Mutating** |
| Adjust priority | `change_task_in_plan_priority_by_id`, `change_workflow_in_plan_priority_by_id` | **Mutating** |
| Adjust workstation limit / fence / state | `update_workstation_limit_by_id`, `update_workstation_fence_by_id`, `set_workstation_online`, `set_workstation_offline` | **Mutating** |
| Change resource quantity | `update_resource_quantity_by_id` | **Mutating** |
| Submit job / job stream | `submit_task`, `get_workflow_definition_submit_info` then `submit_workflow` | **Mutating** |
| Browse and submit catalog service | `list_services`, `get_service_by_id`, `submit_service`, `get_service_execution_by_id` | **Mutating (submit)** |
| Find definitions | `query_definitions` (`objectType`, `keyFilter`, `oqlFilter`) | Read-Only |
| Inspect one definition | `get_definition` | Read-Only |
| Learn the fields of a definition type | `get_definition_type_schema` | Read-Only |
| Discover job type plugins | `list_plugins`, `get_plugin_schema` (`pluginName`) | Read-Only |
| Convert definitions between SchedLang, JSON and YAML | `convert` (`content`, `fromFormat`, `toFormat`) | Read-Only |
| Add a definition | `create_definition` | **Mutating** |
| Change properties (one or many) | `patch_definition` (`objectIds` list, `changes`) | **Mutating** |
| Rewrite a whole definition | `replace_definition` | **Mutating** |
| Remove a definition | `delete_definition` | **Mutating** |

---

## Core Procedures

### 1. Job Failure Diagnostics
When a job fails (`ABEND` or `FAIL`):
1. Locate the job: `query_tasks_in_plan(taskKeyFilter=..., statusFilter="ABEND,FAIL")`.
2. Review operator instructions: `get_operator_instructions(taskId)`.
3. Fetch output: `get_task_log(runId=<last run id>, fromBottom=true)`.
4. Inspect runtime variables if needed: `get_task_json_context(taskRunId=<run id>)`.
5. Identify the root cause and present remediation options. If the fix is a definition change, continue with procedure 5.

### 2. Resolving Stuck or Blocked Jobs
1. Check the job status:
   - `HOLD`: predecessor incomplete or explicit hold. Review dependencies.
   - `FENCE`: job priority is below the workstation fence.
   - `WAIT`: resource dependency unsatisfied. Inspect resources.
   - `READY` but not running: workstation limit reached or workstation not linked/online.
2. Propose recovery: release dependencies, adjust priority (`101` bypasses limits and resource dependencies), raise the workstation limit, or lower the fence. Always obtain confirmation first.

### 3. Job Recovery Actions
- **Rerun:** `rerun_task_in_plan_by_run_id(runId=<last run id>)`, optionally with `rerunDetails` (priority, step, variables, workstation).
- **Cancel:** prefer `pending: true` on `cancel_task_in_plan_by_id`, so successors are released only when their other dependencies are satisfied.
- **Manual completion:** if the issue was resolved outside the scheduler, `confirm_task_in_plan_by_id(taskId, status="SUCC")`.

### 4. Self-Service Catalog
1. `list_services(nameFilter=...)`, then `get_service_by_id(serviceId)` for the input parameters.
2. Validate required inputs with the user and ask for confirmation.
3. `submit_service(serviceId, parameters={...})`; track it with `get_service_execution_by_id(executionId)`.

### 5. Create or Change Definitions
1. `get_definition_type_schema(objectType)`; for a job definition, also `list_plugins` then `get_plugin_schema`.
2. To change: `query_definitions` to locate, `get_definition` to read the current state.
3. Show the draft or the minimal `changes` object to the user (nested objects merge; arrays and scalars are replaced whole).
4. After confirmation, `create_definition` or `patch_definition(objectType, objectIds=[...], changes)`. Report `updated` and `failed` entries; writes are not transactional.
