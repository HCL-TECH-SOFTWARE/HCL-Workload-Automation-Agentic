# Plan Tool Reference

Tools that act on the plan. **Read-Only** tools can run without confirmation; **Mutating** tools always need user confirmation first.

## 1. Job Streams in Plan

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_workflows_in_plan` | Read-Only | Search job streams by key, status, or OQL. | `workflowKeyFilter`, `statusFilter`, `oqlFilter`, `limit`, `offset` |
| `get_workflow_in_plan_by_id` | Read-Only | Full details of a job stream in plan. | `workflowId` |
| `get_workflow_definition_submit_info` | Read-Only | Variables required to submit a job stream definition. | `workflowKeyFilter`, `oqlFilter`, `limit`, `offset` |
| `submit_workflow` | **Mutating** | Submit a job stream into the plan. | `workflowDefinitionId`, `variables`, `startTime` (ISO-8601 UTC) |
| `cancel_workflow_in_plan_by_id` | **Mutating** | Cancel a job stream. | `workflowId`, `pending` (default `true`) |
| `change_workflow_in_plan_priority_by_id` | **Mutating** | Change job stream priority (0–101). | `workflowId`, `priority` |
| `release_all_workflow_in_plan_dependencies_by_id` | **Mutating** | Release all dependencies of a job stream. | `workflowId` |

## 2. Jobs in Plan

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_tasks_in_plan` | Read-Only | Search jobs by key, status, or OQL. | `taskKeyFilter`, `statusFilter`, `oqlFilter`, `limit`, `offset` |
| `get_task_in_plan_by_id` | Read-Only | Full details of a job in plan. | `taskId` |
| `get_task_log` | Read-Only | Output log of a job run. | `runId`, `fromBottom`, `maxLines` (default 250, max 1000), `regex`, `startFrom` |
| `get_task_json_context` | Read-Only | Runtime JSON context and variables of a run. | `taskRunId` (a `jobRunId` from `query_task_history_runs`) |
| `get_operator_instructions` | Read-Only | Operator instructions / runbook for a job. | `taskId` |
| `query_task_history_runs` | Read-Only | OQL query over job history runs. | `oqlFilter`, `includeContext`, `limit`, `offset` |
| `submit_task` | **Mutating** | Submit a job from its job definition key. | `taskKey`, `alias`, `startTime` (ISO-8601 UTC) |
| `rerun_task_in_plan_by_run_id` | **Mutating** | Rerun the latest run of a job. | `runId`, `rerunDetails` (priority, step, variables, workstation, scheduling) |
| `kill_task_in_plan_by_id` | **Mutating** | Terminate a running job. | `taskId` |
| `cancel_task_in_plan_by_id` | **Mutating** | Cancel a job. | `taskId`, `pending` (default `true`) |
| `confirm_task_in_plan_by_id` | **Mutating** | Manually confirm `SUCC` or `ABEND`. | `taskId`, `status`, `outputConditions` |
| `change_task_in_plan_priority_by_id` | **Mutating** | Change job priority (0–101). | `taskId`, `priority` |
| `release_all_task_in_plan_dependencies_by_id` | **Mutating** | Release all dependencies holding the job. | `taskId` |

## 3. Workstations

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_workstations_in_plan` | Read-Only | Search workstations. | `workstationKeyFilter`, `oqlFilter`, `limit`, `offset` |
| `get_workstation_in_plan_by_id` | Read-Only | Workstation details, state, limit, fence. | `workstationId` |
| `set_workstation_online` | **Mutating** | Bring a workstation online. | `workstationId` |
| `set_workstation_offline` | **Mutating** | Take a workstation offline. | `workstationId` |
| `update_workstation_limit_by_id` | **Mutating** | Set the maximum concurrent jobs (`>= 0`). | `workstationId`, `limit` |
| `update_workstation_fence_by_id` | **Mutating** | Set the priority fence (`>= 0`). | `workstationId`, `fence` |

## 4. Resources

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_resources_in_plan` | Read-Only | Search resources and availability. | `resourceKeyFilter`, `oqlFilter`, `limit`, `offset` |
| `get_resource_in_plan_by_id` | Read-Only | Resource in plan details. | `resourceId` |
| `update_resource_quantity_by_id` | **Mutating** | Update the available quantity. | `resourceId`, `quantity` |

## 5. Self-Service Catalog

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `list_services` | Read-Only | List published catalog services. | `nameFilter`, `tagFilter`, `oqlFilter`, `limit`, `offset` |
| `get_service_tags` | Read-Only | All available service tags. | none |
| `get_service_by_id` | Read-Only | Service definition and input parameters. | `serviceId` |
| `submit_service` | **Mutating** | Launch a catalog service. | `serviceId`, `parameters` (JSON object), `startTime` |
| `get_service_execution_by_id` | Read-Only | Track a service execution. | `executionId` |

## 6. Utilities

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `get_query_object_schema` | Read-Only | JSON Schema of a plan query object; use its property paths in OQL. | `objectType` (`JobInPlan`, `JobStreamInPlan`, `WorkstationInPlan`, `ResourceInPlan`, `JobHistoryRun`), `expandReferences` (default `true`) |
| `convert_to_instant` | Read-Only | Local date and time in a time zone to a UTC ISO-8601 instant. | `localDateTime`, `timeZone` |
| `convert_to_local_date_time` | Read-Only | UTC ISO-8601 instant to local time in a time zone. | `instant`, `timeZone` |
