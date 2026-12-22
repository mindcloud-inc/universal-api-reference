# <img src="https://images.mindcloud.co/apps/icons/nocodb_1774297909065.png" alt="NocoDB logo" width="28" height="28"> NocoDB: Universal API

NocoDB: Manage bases, tables, fields, and records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nocoDB/latest
- **Category:** IT Operations / Database
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nocodb.com
- **Vendor API docs:** https://nocodb.com/docs/product-docs/developer-resources/rest-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nocoDB/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Attachment to Cell](actions/upload-attachment-to-cell.md) | create | Uploads an attachment to a NocoDB cell. |

### Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Base](actions/create-base.md) | create | Creates a new base in NocoDB. |
| [Delete Base](actions/delete-base.md) | delete | Deletes an existing base from NocoDB. |
| [Get Base](actions/get-base.md) | read | Retrieves details for a base from NocoDB. |
| [List Bases](actions/list-bases.md) | read | Retrieves bases in a NocoDB workspace. |
| [Update Base](actions/update-base.md) | update | Updates details for a base in NocoDB. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in a NocoDB table. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from NocoDB. |
| [Get Field](actions/get-field.md) | read | Retrieves details for a field from NocoDB. |
| [Update Field](actions/update-field.md) | update | Updates details for a field in NocoDB. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Count Table Records](actions/count-table-records.md) | read | Counts records in a NocoDB table. |
| [Create Table Records](actions/create-table-records.md) | create | Creates new records in a NocoDB table. |
| [Delete Table Records](actions/delete-table-records.md) | delete | Deletes records from a NocoDB table. |
| [Get Record](actions/get-record.md) | read | Retrieves a single record from a NocoDB table. |
| [Link Records](actions/link-records.md) | create | Links records through a NocoDB link field. |
| [List Linked Records](actions/list-linked-records.md) | read | Retrieves linked records from a NocoDB link field. |
| [List Table Records](actions/list-table-records.md) | read | Retrieves records from a NocoDB table. |
| [Unlink Records](actions/unlink-records.md) | delete | Unlinks records from a NocoDB link field. |
| [Update Table Records](actions/update-table-records.md) | update | Updates records in a NocoDB table. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a new table in NocoDB. |
| [Delete Table](actions/delete-table.md) | delete | Deletes an existing table from NocoDB. |
| [Get Table](actions/get-table.md) | read | Retrieves table schema details from NocoDB. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables in a NocoDB base. |
| [Rename Table](actions/rename-table.md) | update |  |
| [Update Table Description](actions/update-table-description.md) | update |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves accessible workspaces from your NocoDB account. |

