# Definition Procedures

Step-by-step procedures for definitions. Every write step requires user confirmation first.

> After any create, patch, replace, or delete, tell the user the change reaches the plan only after the next FINAL / JnextPlan run.

## Create
1. Schema: `get_definition_type_schema(objectType)`. For job definitions: `list_plugins`, then `get_plugin_schema(pluginName)`.
2. Check for an existing definition with the same key: `query_definitions(objectType, keyFilter=<key>)`.
3. Present the draft; on approval call `create_definition`.
4. Verify with `get_definition(objectType, id)` and report the key.

If the call fails with "Invalid definition: ... Unrecognized field", fix the property name against the schema; do not retry blindly.

## Patch (one or many)
1. Find targets: `query_definitions` (page with `limit`/`offset`; never patch from an unbounded guess).
2. Read one with `get_definition` to confirm the property path and current value.
3. Build `changes` with only the properties to change.
4. Show the target keys and the change; on approval call `patch_definition(objectType, objectIds, changes)`.
5. Check `failed`; report failures with their ids and offer a retry for those ids only.

Arrays are replaced whole: send every element that should remain.

## Replace
1. `get_definition`, edit a copy, show the before/after difference.
2. On approval `replace_definition(objectType, objectId, newDefinition)`. Server-owned values are kept from the stored object.

## Delete
1. `get_definition` and show the key.
2. Ask for explicit approval naming the key; then `delete_definition`.
3. Report `deletedObjects` / `deletedCount`; dependent objects may be listed there.

## When to Use Plan Tools Instead
Use the plan tools when the request is about plan instances: status, logs, rerun, cancel, release dependencies, priority, workstation limits or fences, or submitting jobs, job streams, or services.

---

## Common Errors

| Symptom | Likely cause | Verify | Fix |
| :--- | :--- | :--- | :--- |
| `Invalid definition/newDefinition/changes: ... Unrecognized field` | Typo, or a property that does not exist on this type or plugin | `get_definition_type_schema` (and `get_plugin_schema` for job definitions) | Correct the property name; do not retry the same payload |
| `The kind '...' does not match objectType '...'` | `kind` in the payload differs from `objectType` | Compare both | Align them |
| `Model property is not writable: id` (or `abstractId`, `modifiedBy`, `modifiedTime`) | Server-owned field sent in a patch | Inspect `changes` | Remove the field |
| `Model kind is not supported by this engine` / `No model API service is registered` | Kind not available | Check the `objectType` allowed values | Pick a supported kind; if it should exist, escalate |
| `Unsupported definition type` from `get_definition_type_schema` | Unknown type name | Use the allowed values list | Use a listed name, e.g. `JobDefinition` |
| `limit` rejected | Above the 1000 cap | Check the argument | Lower `limit` and page with `offset` |
| `objectIds must contain at least one identifier` / `At most 100 ...` | Empty, blank, or too many ids | Count the ids | Fix the list or split into batches |
| `patch_definition` returns `failed` entries | Per-object write error (conflict, validation, lock) | Read each `error`; `get_definition` that id | Fix the cause and retry only the failed ids; the others were already written |
| Plugin schema not found | Wrong plugin name | `list_plugins` | Use the exact `pluginName` listed |

## Escalation

Suspected data corruption, unexpected deletions, or partial writes across many definitions: stop, report exactly what the tool results show, and escalate rather than attempting repairs.
