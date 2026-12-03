# Table Uniqueness and Indexes (Ограничения уникальности и индексы)

## Metadata JSON

Each storable metaobject's `header` and every entry in `detailTables` has its own `indexes` and `uniqueConstraints`. Use one or more distinct stored columns (`kind = 0`) from that table. Give each new definition a fresh UUID v4 and retain existing definition UIDs when editing them. Use the actual column `uid` in the object.

- Use `indexes` to speed up lookups and filtering. An index allows repeated values. List `columns` as ordered `{ "columnUid": "<uid>", "direction": 0 }` entries, with the most relevant leading fields for the queries. The physical index uses ascending order for every field. The JSON retains `direction` for compatibility. When adding an index, check for an existing index with the same ordered list of column UIDs. Reversing the sequence defines a different index.
- Use `uniqueConstraints` to enforce a business key in the database. A definition has `uid`, `columnUids` (an array of column UIDs), and numeric `scope`. The same set of column UIDs is a duplicate within the same scope regardless of order. An ordinary index and a constraint can coexist.
- Use `scope: 0` for a header, where the key is checked across all rows. For a detail table, use `scope: 1` for rows of each owner (the default) or `scope: 0` for all rows of that detail table across owners. Keep the system owner column `object_uid` out of `columnUids`. The platform includes it automatically for owner scope. Use an explicit scope in new JSON to show which behavior was requested.

This example shows `uniqueConstraints` for a detail table where product and batch together must be unique within an owner.

```json
{
  "uniqueConstraints": [
    {
      "uid": "<new-uuid-v4>",
      "columnUids": ["<product-column-uid>", "<batch-column-uid>"],
      "scope": 1
    }
  ]
}
```

## Kind Defaults and Constructor

- For a new object, read the storable kind's top-level `indexes` and `uniqueConstraints` in `system/kinds/kind.<name>.json`. Copy the definitions into the new header with fresh definition UIDs. In `indexes[].columns[].columnUid` and `uniqueConstraints[].columnUids`, replace each standard column UID with the matching header column's new UID via `standardColumnUid`. Keep the kind's field order and use table scope for its constraints. An explicit `indexes: []` in the kind means the new header inherits no indexes. Only older exports with omitted or null `indexes` fall back to `standardColumns[].hasIndex`.
- In the constructor, open **Индексы и ограничения уникальности** from **Колонки** for the header or from the named detail table. Use the dialog for composite definitions and table-wide uniqueness on a detail table. In a column card, **Индекс** toggles the one-field ordinary index. **Уникальное** toggles header uniqueness and **Уникальное в пределах владельца** toggles detail uniqueness for one owner.
- To set defaults, edit the storable kind in the constructor via **Стандартные колонки → Индексы и ограничения уникальности**. A change to a kind applies to objects created afterwards. Edit the existing object's own header or detail table to change its definitions. Export the updated settings before using the kind as a template.
- In an existing workspace, configure the one-field **Код** (`code`) constraint on the **Перечисление** kind before creating enums. For existing enums, add the constraint to each required header.

## Existing Data and Legacy Flags

- `dataSettings.unique` is obsolete. Define the intended business keys explicitly in `uniqueConstraints`. Physical constraints previously created by the old flag can still be active. When migrating a test model, record the old settings and schema, then verify the table, columns, and origin of each constraint before manually removing any confirmed legacy custom constraint. Configure the intended rules on the saved kinds and existing tables.
- PostgreSQL and Microsoft SQL Server 2016 or later enforce uniqueness. A conflict rolls back the metadata save/import or the data write that caused it. Check the reported table and fields using the configured scope. Keys of objects in the recycle bin remain reserved until permanent deletion. For optional fields use the database's `NULL` semantics. PostgreSQL allows duplicates with `NULL` in a key by default. SQL Server rejects the same key with the same `NULL` positions.

BaSYS source documentation `Docs/ru/metadata/tableUniquenessAndIndexes.md`.
