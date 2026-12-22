# <img src="https://images.mindcloud.co/apps/icons/images-1_1773680096632.jpeg" alt="Caspio logo" width="28" height="28"> Caspio: Universal API

Tenant-scoped Caspio REST API wrapper for tables, views, files, and record operations on d2hbw900.caspio.com.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/caspio/latest
- **Category:** IT Operations / Database
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.caspio.com/
- **Vendor API docs:** https://d2hbw900.caspio.com/integrations/rest/swagger

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List File Folders](actions/list-file-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caspio/actions/list-file-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves detailed file metadata from Caspio. |
| [List Files](actions/list-files.md) | read | Retrieves all available files from Caspio. |

### File Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Folder Metadata](actions/get-file-folder-metadata.md) | read | Retrieves file folder metadata from Caspio. |
| [List File Folders](actions/list-file-folders.md) | read | Retrieves all file folders from Caspio. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table](actions/get-table.md) | read | Retrieves a single table from Caspio. |
| [List Tables](actions/list-tables.md) | read | Retrieves all available tables from Caspio. |

### Table Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Table Attachment](actions/delete-table-attachment.md) | delete | Deletes a table attachment from Caspio. |
| [Download Table Attachment](actions/download-table-attachment.md) | read | Downloads a table attachment from Caspio. |
| [Get Table Attachment Metadata](actions/get-table-attachment-metadata.md) | read | Retrieves table attachment metadata from Caspio. |
| [Rename Table Attachment](actions/rename-table-attachment.md) | update | Updates table attachment metadata in Caspio. |
| [Upload Table Attachment](actions/upload-table-attachment.md) | update | Uploads a table attachment to Caspio. |

### Table Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Field](actions/get-table-field.md) | read | Retrieves a table field from Caspio. |
| [List Table Fields](actions/list-table-fields.md) | read | Retrieves all table fields from Caspio. |

### Table Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table Record](actions/create-table-record.md) | create | Creates a new table record in Caspio. |
| [Delete Table Records](actions/delete-table-records.md) | delete | Deletes existing table records from Caspio. |
| [List Table Records](actions/list-table-records.md) | read | Retrieves all table records from Caspio. |
| [Update Table Records](actions/update-table-records.md) | update | Updates existing table records in Caspio. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [Get View](actions/get-view.md) | read | Retrieves a single view from Caspio. |
| [List Views](actions/list-views.md) | read | Retrieves all available views from Caspio. |

### View Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete View Attachment](actions/delete-view-attachment.md) | delete | Deletes a view attachment from Caspio. |
| [Download View Attachment](actions/download-view-attachment.md) | read | Downloads a view attachment from Caspio. |
| [Get View Attachment Metadata](actions/get-view-attachment-metadata.md) | read | Retrieves view attachment metadata from Caspio. |
| [Rename View Attachment](actions/rename-view-attachment.md) | update | Updates view attachment metadata in Caspio. |
| [Upload View Attachment](actions/upload-view-attachment.md) | update | Uploads a view attachment to Caspio. |

### View Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get View Field](actions/get-view-field.md) | read | Retrieves a view field from Caspio. |
| [List View Fields](actions/list-view-fields.md) | read | Retrieves all view fields from Caspio. |

### View Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create View Record](actions/create-view-record.md) | create | Creates a new view record in Caspio. |
| [Delete View Records](actions/delete-view-records.md) | delete | Deletes existing view records from Caspio. |
| [List View Records](actions/list-view-records.md) | read | Retrieves all view records from Caspio. |
| [Update View Records](actions/update-view-records.md) | update | Updates existing view records in Caspio. |

