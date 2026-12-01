# Key Filters and OQL

How to build key filters and OQL expressions for the Workload Automation query tools.

## Key Principles

- **Human-readable:** keys are path strings that identify the object hierarchy. Show keys to users rather than internal UUIDs.
- **Default to broad search:** unless the user gives a fully qualified path, start with the default wildcard filter and narrow down.
- **Copy real formats:** when unsure, copy the key format from a real query result for that object type rather than composing it from memory.
- **Wildcards:**
  - `@` matches zero or more characters (`PAYROLL@` matches `PAYROLL`, `PAYROLL_DAILY`).
  - `?` matches exactly one character.
  - **Never** use `%`, `_`, or `*`.

---

## Key Formats

| Object Type | Key Structure | Example |
| :--- | :--- | :--- |
| **Job in plan** | `/<wks_folder>/<wks_name>#/<folder>/<job_stream>.<job>` | `/MASTER#/PAYROLL/DAILY.PROCESS` |
| **Job stream in plan** | `/<wks_folder>/<wks_name>#/<folder>/<job_stream>` | `/MASTER#/PAYROLL/DAILY` |
| **Job stream definition** | `/<wks_folder>/<wks_name>#/<folder>/<job_stream>` | `/MASTER#/PAYROLL/DAILY` |
| **Job definition** (for `submit_task`) | `/<wks_folder>/<wks_name>#/<folder>/<job_definition>` | `/AGENT1#/PAYROLL/EXTRACT` |
| **Workstation** | `/<folder>/<workstation>` | `/MASTER` or `/LINUX/AGENT1` |
| **Resource in plan** | `/<wks_folder>/<wks_name>#/<resource>` | `/MASTER#/DB_CONNECTIONS` |

## Default Key Filters

| Filter | Default |
| :--- | :--- |
| `taskKeyFilter` (jobs in plan) | `/@/@#/@/@.@` |
| `workflowKeyFilter` (job streams in plan and definitions) | `/@/@#/@/@` |
| `workstationKeyFilter` | `/@/@` |
| `resourceKeyFilter` | `/@/@#/@` |
| `keyFilter` (`query_definitions`) | `/@/@#/@/@`; for kinds not tied to a workstation give a plain path, e.g. `/<folder_path>/<name>` |

## Partial Key Input

- **Path without workstation:** prepend only the workstation wildcard.
  - `/fld1/js2` → `@/@#/fld1/js2`
  - `fld1/js2` → `@/@#/fld1/js2`
  - `/server1#/fld1/js2` → keep as is.
- **Bare name:** wrap it in wildcards.
  - Job stream `PAYROLL_RUN` → `@/@#/@/@PAYROLL_RUN@`
  - Job `BACKUP` → `@/@#/@/@.@BACKUP@`

| User Input | Incorrect | Correct | Reason |
| :--- | :--- | :--- | :--- |
| `/fld1/js2` | `@/@#/@/fld1/js2` | `@/@#/fld1/js2` | Do not insert an extra `/@` before the given folder path. |
| `DAILY*` | `@/@#/@/DAILY*` | `@/@#/@/DAILY@` | Wildcards use `@`, not `*`. |
| `JOB_A` | `/JOB_A` | `@/@#/@/@.JOB_A` | Jobs need the workstation and job stream patterns. |

For definitions, the filter is parsed per kind: a `;` is rejected and a syntax error returns an invalid-filter error. Non-matching warnings come back in `warnings`; report them.

---

## OQL

OQL filters resemble a SQL `WHERE` clause over the JSON attribute paths of the object.

### Field Names
- **Plan objects:** call `get_query_object_schema(objectType)` and use its property paths. Object types: `JobInPlan`, `JobStreamInPlan`, `WorkstationInPlan`, `ResourceInPlan`, `JobHistoryRun`.
- **Definitions:** use the field names from `get_definition_type_schema`. Plan fields such as `status` or `startTime` do not exist on definitions.
- **Job history runs** (`query_task_history_runs`): fields include `jobName`, `jobStreamName`, `jobStreamFolder`, `workstationName`, `status`, `returnCode`, `startTime`, `endTime`, `jobRunId`, `jobInPlanId`, `jobDefinitionAbstractId`.
- Never guess a field: if the schema does not list it, ask the user or inspect a real result.

### Operators

| Operator | Usage | Example |
| :--- | :--- | :--- |
| `=`, `!=` | Equality / inequality | `status = 'ABEND'` |
| `<`, `<=`, `>`, `>=` | Comparisons | `priority > 50` |
| `IN`, `NOT IN` | List inclusion | `status IN ['ABEND', 'FAIL']` |
| `LIKE`, `NOT LIKE` | Pattern match | `name LIKE '@BACKUP@'` |
| `ILIKE` | Case-insensitive match | `name ILIKE '@report@'` |

- `AND`, `OR`, `NOT` are upper case.
- Strings in single quotes (`'SUCC'`), lists in square brackets (`['READY', 'EXEC']`), numbers and booleans unquoted.
- Wildcards `@` and `?` only; **never** `%` or `_`.
- Sorting: `ORDER BY <field> ASC|DESC`, e.g. `status = 'ABEND' ORDER BY startTime DESC`.

### Examples

```sql
-- Jobs in plan (JobInPlan)
status IN ['ABEND', 'FAIL']
status = 'HOLD' AND priority = 0

-- Job history runs (JobHistoryRun)
jobName = 'BACKUP' AND status = 'ABEND'
jobStreamFolder = '/PROD/' AND startTime >= '2026-10-20T00:00:00Z' ORDER BY startTime DESC

-- Definitions
name = 'MyFolder'
description LIKE '@test@'
```

---

## Paging

- `limit` defaults to the tool default; `query_definitions` caps it at 1000. Page with `offset`, and use `total_count` (when present) to know how many pages remain.
- Before a bulk `patch_definition`, page through the full candidate set and show the user the count and a sample of keys.
