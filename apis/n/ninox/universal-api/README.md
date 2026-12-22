# <img src="https://images.mindcloud.co/apps/icons/ninox_1773758936539.png" alt="Ninox logo" width="28" height="28"> Ninox: Universal API

Manage Ninox workspaces, databases, tables, records, and files

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ninox/latest
- **Category:** IT Operations / Database
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ninox.com
- **Vendor API docs:** https://forum.ninox.com/t/83yzlg7/introduction-to-ninox-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download File](actions/download-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninox/actions/download-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "team_id",
    "dbId": "database_id",
    "tableId": "A",
    "recordId": "1",
    "file": "invoice.pdf"
  }
}'
```

## Actions (25)

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Schema](actions/get-database-schema.md) | read | Retrieves a database schema from Ninox. |
| [List Databases](actions/list-databases.md) | read | Retrieves multiple databases from Ninox. |

### Database Change

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Changes](actions/get-database-changes.md) | read | Retrieves database changes from Ninox by sequence number. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from a Ninox record. |
| [Download File](actions/download-file.md) | read | Retrieves a file from a Ninox record. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to a Ninox record. |

### File Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves metadata for a file in Ninox. |
| [List File Metadata](actions/list-file-metadata.md) | read | Retrieves metadata for files in a Ninox record. |

### File Thumbnail

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Thumbnail](actions/get-file-thumbnail.md) | read | Retrieves a file thumbnail from a Ninox record. |

### Query Result

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Read-Only Query Via GET](actions/execute-read-only-query-via-get.md) | read | Executes a read-only database query in Ninox. |
| [Execute Read-Only Query Via POST](actions/execute-read-only-query-via-post.md) | read | Executes a read-only database query in Ninox. |
| [Execute Writable Query](actions/execute-writable-query.md) | update | Executes a writable database query in Ninox. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Records](actions/create-or-update-records.md) | create | Creates or updates multiple records in a Ninox table. |
| [Delete Record](actions/delete-record.md) | delete | Deletes a record from a Ninox table. |
| [Delete Records](actions/delete-records.md) | delete | Deletes multiple records from a Ninox table. |
| [Find Record By POST](actions/find-record-by-post.md) | read | Finds a record in Ninox by filters. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a Ninox table. |
| [List Records](actions/list-records.md) | read | Retrieves records from a Ninox table. |
| [Update Record](actions/update-record.md) | update | Updates a record in a Ninox table. |

### Record Change

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record Changes](actions/get-record-changes.md) | read | Retrieves record changes from Ninox by sequence number. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Schema](actions/get-table-schema.md) | read | Retrieves a table schema from Ninox. |
| [List Tables](actions/list-tables.md) | read | Retrieves table schemas from Ninox. |

### Table Change

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Changes](actions/get-table-changes.md) | read | Retrieves table changes from Ninox by sequence number. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Ninox. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves multiple workspaces from Ninox. |

