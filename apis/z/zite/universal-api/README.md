# <img src="https://images.mindcloud.co/apps/icons/zite_1774992036291.png" alt="Zite logo" width="28" height="28"> Zite: Universal API

Manage Zite databases, tables, fields, records, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zite/latest
- **Category:** IT Operations / Database
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zite.com/
- **Vendor API docs:** https://fillout.com/help/database/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Databases](actions/get-databases.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zite/actions/get-databases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a new table in a Zite database. |
| [Delete Table](actions/delete-table.md) | delete | Deletes an existing table from a Zite database. |
| [Update Table](actions/update-table.md) | update | Updates an existing table in a Zite database. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in a Zite table. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from a Zite table. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in a Zite table. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a new database in Zite. |
| [Delete Database](actions/delete-database.md) | delete | Deletes an existing database from Zite. |
| [Get Database by ID](actions/get-database-by-id.md) | read | Retrieves a specific database from Zite by ID. |
| [Get Databases](actions/get-databases.md) | read | Retrieves all databases available in Zite. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from a Zite table. |
| [Get Record by ID](actions/get-record-by-id.md) | read | Retrieves a specific record from Zite by ID. |
| [List Records](actions/list-records.md) | read | Retrieves records from a specific Zite table. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in a Zite table. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in a Zite table. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook for a Zite database. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from a Zite database. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook subscriptions for a Zite database. |

