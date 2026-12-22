# <img src="https://images.mindcloud.co/apps/icons/quickbase-icon_1782394265009.png" alt="Quickbase logo" width="28" height="28"> Quickbase: Universal API

Manage Quickbase apps, tables, fields, and records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quickbase/latest
- **Category:** IT Operations / Database
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.quickbase.com/
- **Vendor API docs:** https://developer.quickbase.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get App](actions/get-app.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/get-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

## Actions (20)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get App](actions/get-app.md) | read | Retrieves a Quickbase app by ID. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Field](actions/create-a-field.md) | create | Creates a new field in Quickbase. |
| [Delete Field(s)](actions/delete-fields.md) | delete | Deletes existing fields from a Quickbase table. |
| [Get Field](actions/get-field.md) | read | Retrieves a Quickbase field by ID. |
| [Get Fields for a Table](actions/get-fields-for-a-table.md) | read | Retrieves all fields in a Quickbase table. |
| [Update a Field](actions/update-a-field.md) | update | Updates an existing field in Quickbase. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Table](actions/create-a-table.md) | create | Creates a new table in Quickbase. |
| [Delete a Table](actions/delete-a-table.md) | delete | Deletes an existing table from Quickbase. |
| [Delete Record(s)](actions/delete-records.md) | delete | Deletes records from a Quickbase table. |
| [Get a Table](actions/get-a-table.md) | read | Retrieves a Quickbase table by ID. |
| [Get Records Modified Since](actions/get-records-modified-since.md) | read | Retrieves Quickbase records modified after a specified timestamp. |
| [Get Tables for an App](actions/get-tables-for-an-app.md) | read | Retrieves all tables in a Quickbase app. |
| [Insert/Update Record(s)](actions/insert-update-records.md) | create | Creates Quickbase records, or updates matching records if they exist. |
| [Query for Data](actions/query-for-data.md) | read | Queries records from a Quickbase table. |
| [Update a Table](actions/update-a-table.md) | update | Updates an existing table in Quickbase. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Run a Formula](actions/run-a-formula.md) | read | Evaluates a Quickbase formula and returns the result. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Report](actions/get-a-report.md) | read | Retrieves a Quickbase report by ID. |
| [Get Reports for a Table](actions/get-reports-for-a-table.md) | read | Retrieves all reports for a Quickbase table. |
| [Run a Report](actions/run-a-report.md) | read | Runs a Quickbase report and returns its results. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Roles](actions/get-roles.md) | read | Retrieves all roles in a Quickbase app. |

