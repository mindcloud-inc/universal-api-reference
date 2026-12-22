# <img src="https://images.mindcloud.co/apps/icons/zoho-tables_1774034752271.png" alt="Zoho Tables logo" width="28" height="28"> Zoho Tables: Universal API

Manage Zoho Tables workspaces, bases, tables, fields, and records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoTables/latest
- **Category:** IT Operations / Database
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tables.zoho.com
- **Vendor API docs:** https://tables.zoho.com/help/api/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Portals](actions/list-portals.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoTables/actions/list-portals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Base](actions/create-base.md) | create | Creates a new base in Zoho Tables. |
| [Delete Base](actions/delete-base.md) | delete | Deletes an existing base from Zoho Tables. |
| [Duplicate Base](actions/duplicate-base.md) | create | Creates a duplicate base in Zoho Tables. |
| [List Base](actions/list-base.md) | read | Retrieves all bases from Zoho Tables. |
| [Search Bases](actions/search-bases.md) | read | Finds bases in Zoho Tables by search string. |
| [Update Base](actions/update-base.md) | update | Updates an existing base in Zoho Tables. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in Zoho Tables. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from Zoho Tables. |
| [List Fields](actions/list-fields.md) | read | Retrieves all fields from Zoho Tables. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in Zoho Tables. |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [List Portals](actions/list-portals.md) | read | Retrieves all portals from Zoho Tables. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in Zoho Tables. |
| [Delete Record](actions/delete-record.md) | delete | Deletes a record from Zoho Tables. |
| [Fetch Records with Criteria](actions/fetch-records-with-criteria.md) | read | Finds records in Zoho Tables by criteria or record IDs. |
| [List Records](actions/list-records.md) | read | Retrieves table records from Zoho Tables. |
| [Update Records](actions/update-records.md) | update | Updates records in Zoho Tables by criteria or record IDs. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a new table in Zoho Tables. |
| [Delete Table](actions/delete-table.md) | delete | Deletes an existing table from Zoho Tables. |
| [Duplicate Table](actions/duplicate-table.md) | create | Creates a duplicate table in Zoho Tables. |
| [List Tables](actions/list-tables.md) | read | Retrieves all tables from Zoho Tables. |
| [Update Table](actions/update-table.md) | update | Updates an existing table in Zoho Tables. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read | Retrieves all views from Zoho Tables. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Zoho Tables. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves all workspaces from Zoho Tables. |

