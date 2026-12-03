---
name: bs-create-delete-workflow
description: >-
  Create or edit a BaSYS workflow (процесс) that deletes data objects by
  primary key using the built-in data_object_delete step. Use for workflow
  requests to remove selected or obsolete records, clear register entries,
  or move reference objects to the trash (удалить записи, очистить регистр,
  поместить объекты в корзину).
---

# Create Delete Workflow (Процесс удаления объектов данных)

1. Identify the target metaobject and the selection criteria from the request and metadata. Read its settings and `system/kinds/` to verify the primary key, `storeData = true`, and the two UIDs. Each delete step targets one metaobject.
2. Choose a key source. For a workflow parameter use an expression such as `_parameters.objectId`. To select keys with a query, use a `java_script` step named `objects_to_delete` that returns the result of `await from(...).select(...).where(...).query()`. Select the primary key and apply the requested criteria. Store the script in `workflow.{name}.step.objects_to_delete.bjs` and set that step's `expression` to the filename.
3. Add a step with `kindName` set to `data_object_delete` and `kindUid` set to `3e8b2c71-5d4a-4f0b-9c6e-1a7d2f9b4e53`. Set `metaObjectKindUid` and `metaObjectUid` from the target metadata.
   - Set `sourcePath` to a synchronous JavaScript expression such as `_data.objects_to_delete`, `_parameters.objectId`, or a synchronous `$m.cleanup.ids()` call. Use the full `_data.<stepName>` expression for a previous step's result. The value can be a scalar key, an object, an array of keys or objects, or a query DataTable. An empty array or table is a no-op. `null` and `undefined` terminate the workflow.
   - Leave `identifierField` empty to use the target primary key's field name. Set it to the input column name when the query aliases the key, for example `record_id`. The lookup always uses the target primary key. Scalars supply the key directly.
4. For a new workflow, create `workflow/{name}/workflow.{name}.json` with `$schema`, `uid`, `name`, `title`, `memo`, `isActive`, `version`, and `steps`. Assign fresh UUIDs to the new workflow and each new step. Set each new step's `previousStepUid` to the preceding step's `uid`, or `""` for the first step. When inserting a step into an existing workflow, update the successor's link and preserve existing names and UIDs. Validate against `system/schemas/workflowSettings.schema.json` from the target BaSYS version.

The kind's `isReference` determines how deletion works. Reference objects go to the trash. Non-reference objects and their detail rows are permanently deleted. Deleting a posted operation also removes its register movements, which stay deleted after restoration. The delete step is a system operation that bypasses the user's delete permission check and `delete` triggers.

Use `_data.<deleteStepName>` when a later step depends on the number or identity of successful deletions. The step logs individual errors and continues processing other keys. Missing objects and objects already in the trash are excluded from the result.
