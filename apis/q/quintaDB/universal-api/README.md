# <img src="https://images.mindcloud.co/apps/icons/quinta-db_1774297865418.png" alt="QuintaDB logo" width="28" height="28"> QuintaDB: Universal API

Build forms, manage databases, and automate business workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quintaDB/latest
- **Category:** IT Operations / Database
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quintadb.com
- **Vendor API docs:** https://quintadb.com/api/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Databases](actions/list-databases.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/list-databases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Action Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Field Action](actions/run-field-action.md) | read | Runs a field action on a QuintaDB record. |
| [Run Field Actions](actions/run-field-actions.md) | read | Runs a field action on multiple QuintaDB records. |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a new database in QuintaDB. |
| [Delete Database](actions/delete-database.md) | delete | Deletes an existing database from QuintaDB. |
| [Get Database](actions/get-database.md) | read | Retrieves a database from QuintaDB by ID. |
| [Get Database By Name](actions/get-database-by-name.md) | read | Finds a database in QuintaDB by name. |
| [List Databases](actions/list-databases.md) | read | Retrieves all available databases from QuintaDB. |
| [Update Database](actions/update-database.md) | update | Updates an existing database in QuintaDB. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in QuintaDB. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from QuintaDB. |
| [Get Field](actions/get-field.md) | read | Retrieves a field from QuintaDB by ID. |
| [List Fields](actions/list-fields.md) | read | Retrieves all fields from a QuintaDB form. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in QuintaDB. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in QuintaDB. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from QuintaDB. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from QuintaDB by ID. |
| [Get Form By Name](actions/get-form-by-name.md) | read | Finds a form in QuintaDB by name. |
| [List Forms](actions/list-forms.md) | read | Retrieves all forms from a QuintaDB database. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in QuintaDB. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Field Total](actions/get-field-total.md) | read | Retrieves a total for a QuintaDB field. |
| [Get Relation Field ID](actions/get-relation-field-id.md) | read | Retrieves a relation field ID from QuintaDB. |
| [Remove File](actions/remove-file.md) | update | Removes a file from a QuintaDB record. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in QuintaDB. |
| [Delete All Records](actions/delete-all-records.md) | delete | Deletes all records from a QuintaDB form. |
| [Delete Many Records](actions/delete-many-records.md) | delete | Deletes multiple selected records from QuintaDB. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from QuintaDB. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from QuintaDB by ID. |
| [List Records](actions/list-records.md) | read | Retrieves records from a QuintaDB form. |
| [Search Records](actions/search-records.md) | read | Finds records in QuintaDB by search criteria. |
| [Update All Records](actions/update-all-records.md) | update | Updates all records in a QuintaDB form. |
| [Update Cell Value](actions/update-cell-value.md) | update | Updates a single cell value in QuintaDB. |
| [Update Many Records](actions/update-many-records.md) | update | Updates multiple selected records in QuintaDB. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in QuintaDB. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from a QuintaDB form. |

