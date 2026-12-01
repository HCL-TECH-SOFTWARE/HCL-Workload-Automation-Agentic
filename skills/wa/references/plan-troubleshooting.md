# Plan Diagnostic and Troubleshooting Procedures

Procedures to diagnose, troubleshoot, and recover workloads in the plan.

---

## 1. Failed or ABEND Job

```
[Job details] ──> [Operator instructions] ──> [Job log] ──> [JSON context] ──> [Workstation check] ──> [Recovery action]
```

1. **Job details:** `get_task_in_plan_by_id(taskId)` or `query_tasks_in_plan(taskKeyFilter=...)`. Note the status (`ABEND`, `FAIL`), return code, workstation, and the last run id.
2. **Operator instructions:** `get_operator_instructions(taskId)`. They often contain runbook steps or known remediations.
3. **Job log:** `get_task_log(runId=<last run id>, fromBottom=true, maxLines=250)`. For long logs use `regex` (e.g. `(?i)error|exception|failed`).
4. **JSON context (if applicable):** find the run with `query_task_history_runs(oqlFilter="jobInPlanId = '<taskId>'")`, then `get_task_json_context(taskRunId=<jobRunId>)` to check resolved inputs and variables.
5. **Workstation:** `get_workstation_in_plan_by_id(workstationId)`. Check whether it is linked and online.

If the root cause is in the definition (wrong command, parameter, or variable), propose a definition change. It reaches the plan only after the next FINAL / JnextPlan run, so a rerun of the current instance still uses the old definition; tell the user.

---

## 2. Stuck or Unstarted Job

| Status | Probable Cause | Diagnosis and Resolution |
| :--- | :--- | :--- |
| **`HOLD`** | Held, or waiting on predecessors. | Inspect dependencies. If approved, `release_all_task_in_plan_dependencies_by_id`. |
| **`FENCE`** | Job priority is below the workstation fence. | Check the fence with `get_workstation_in_plan_by_id`. Lower it with `update_workstation_fence_by_id` or raise the job priority with `change_task_in_plan_priority_by_id`. |
| **`READY`** (not launching) | Workstation limit reached, or workstation offline/unlinked. | Check `limit` and state. Raise with `update_workstation_limit_by_id`, bring online with `set_workstation_online`, or wait for running jobs to finish. |
| **`WAIT`** | Waiting for a resource or an external condition. | `query_resources_in_plan` for available quantity; `update_resource_quantity_by_id` if approved. |
| **`INTRO`** | Job is being launched. | Check workstation connectivity. |

---

## 3. Recovery Decision Matrix

Always confirm with the user before any mutating action.

1. **Rerun (`rerun_task_in_plan_by_run_id`)**
   - When: transient failure resolved, input fixed, or a step restart is wanted.
   - Only the *latest run* of a job can be rerun.
   - Options in `rerunDetails`: workstation, priority, start time, step, variables.
2. **Cancel (`cancel_task_in_plan_by_id`)**
   - `pending=true` (default, preferred): successors still wait for their other predecessors.
   - `pending=false`: immediate cancellation.
3. **Kill (`kill_task_in_plan_by_id`)**
   - When: a running job must be stopped. The job usually ends in `ABEND`.
4. **Confirm (`confirm_task_in_plan_by_id`)**
   - When: the work was done or fixed outside the scheduler, and the job must be marked `SUCC` or `ABEND` without running again.
5. **Adjust priority (`change_task_in_plan_priority_by_id`)**
   - `0` never runs, `100` is the highest. `101` starts the job ignoring resource dependencies and workstation limits.
6. **Release all dependencies (`release_all_task_in_plan_dependencies_by_id`)**
   - When: predecessors cannot complete, but the job must run anyway.

For job streams, use the `*_workflow_in_plan_*` equivalents.

---

## 4. Escalation

Unexpected mass failures, workstations that cannot be linked, or results that do not match the tool output: stop, report exactly what the tools returned, and escalate rather than attempting broad recovery actions.
