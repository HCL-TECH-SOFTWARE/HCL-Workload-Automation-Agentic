# Definition Tool Reference

Tools that act on **definitions**. **Read-Only** tools can run without confirmation; **Mutating** tools always need user confirmation first.

## objectType

`objectType` names the model object kind, e.g. `Folder`, `Calendar`, `JobDefinition`, `JobStream`, `Workstation`, `Resource`, `VariableTable`, `Credentials`, `RunCycleGroup`. Each tool lists the allowed values; unsupported kinds are rejected. `get_definition_type_schema` uses the same names.

## Definition Tools

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_definitions` | Read-Only | Search definitions; filters combine with AND. Default key filter `/@/@#/@/@`. Returns `results`, `total_count`, optional `warnings`. | `objectType`, `keyFilter`, `oqlFilter`, `limit` (max 1000), `offset` |
| `get_definition` | Read-Only | Full model object (kind, key, def, status). | `objectType`, `objectId` |
| `create_definition` | **Mutating** | Creates a definition. Returns `id`, `key`. | `objectType`, `definition` (model object or bare def) |
| `replace_definition` | **Mutating** | Full replacement. `id`, modifier, and modify time are kept from the stored object. Accepts `get_definition` output. | `objectType`, `objectId`, `newDefinition` |
| `patch_definition` | **Mutating** | Merges `changes` into one or more definitions. Returns `updated` (`id`, `key`), `updatedCount`, and `failed` (`id`, `error`) when a write failed. | `objectType`, `objectIds` (1–100), `changes` |
| `delete_definition` | **Mutating** | Deletes a definition. Returns `key`, `deletedObjects`, `deletedCount`. | `objectType`, `objectId` |

### Payload Rules (create / replace / patch)
- Input is strictly parsed: unknown properties (typically typos) are rejected, including in nested objects.
- A model object `{"kind": ..., "def": {...}}` or a bare `def` is accepted. If `kind` is given it must match `objectType`.
- Server-owned fields (`id`, `abstractId`, `modifiedBy`, `modifiedTime`) cannot be set in a patch.
- Patch merge: nested objects merge recursively; arrays and scalars replace the existing value whole (to add one array item, send the full array).
- `objectIds` are trimmed and de-duplicated; all ids are resolved and the patch validated before any write.

## Schema and Plugin Tools

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `get_definition_type_schema` | Read-Only | JSON Schema of a definition type. | `objectType`, `expandReferences` (default `true`) |
| `list_plugins` | Read-Only | Job type plugins with `pluginName`, localized name, and description. | none |
| `get_plugin_schema` | Read-Only | JSON Schema of a plugin's job configuration. | `pluginName` |

## Conversion Tool

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `convert` | Read-Only | Converts definitions between the `SCHEDLANG`, `JSON` and `YAML` text formats. The text is only translated: nothing is read from or saved to the system. | `content`, `fromFormat`, `toFormat` (`SCHEDLANG`, `JSON` or `YAML`; must differ) |

- JSON and YAML definitions are model objects of the form `{"kind": "<objectType>", "def": {...}}`, the same shape as `get_definition` output.
- Unknown properties and invalid syntax are rejected with the parser's message.

## Run Tools

To inspect a run when deciding how to change a definition, use `query_task_history_runs` and `get_task_json_context`. See [plan-tools.md](plan-tools.md).
