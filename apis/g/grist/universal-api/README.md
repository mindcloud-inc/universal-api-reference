# <img src="https://images.mindcloud.co/apps/icons/grist_1771963451648.png" alt="Grist logo" width="28" height="28"> Grist: Universal API

Connect to Grist to read, create, and update tables, records, and metadata so you can automate spreadsheet-database workflows across your tools.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/grist/latest
- **Category:** IT Operations / Database
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://support.getgrist.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Document](actions/get-document.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/get-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string"
  }
}'
```

## Actions (24)

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [Add Columns](actions/add-columns.md) | create | Creates new columns in a Grist table. |
| [Delete Column](actions/delete-column.md) | delete | Deletes a column from a Grist table. |
| [List Columns](actions/list-columns.md) | read | Finds columns in a Grist table. |
| [Replace Columns](actions/replace-columns.md) | update | Replaces columns in a Grist table. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Grist. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Grist. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Grist. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Grist. |
| [List Organizations](actions/list-organizations.md) | read | Finds organizations in Grist. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Records](actions/add-records.md) | create | Creates new records in a Grist table. |
| [Delete Records](actions/delete-records.md) | delete | Deletes records from a Grist table. |
| [List Records](actions/list-records.md) | read | Finds records in a Grist table. |
| [Replace Records](actions/replace-records.md) | update | Replaces records in a Grist table. |
| [Update Records](actions/update-records.md) | update | Updates existing records in a Grist table. |

### Sql

| Action | Operation | Description |
| --- | --- | --- |
| [Run SQL Query](actions/run-sql-query.md) | read | Runs a SQL query in a Grist document. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tables](actions/add-tables.md) | create | Creates new tables in a Grist document. |
| [List Tables](actions/list-tables.md) | read | Finds tables in a Grist document. |
| [Update Tables](actions/update-tables.md) | update | Updates existing tables in a Grist document. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in a Grist document. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from a Grist document. |
| [List Webhooks](actions/list-webhooks.md) | read | Finds webhooks in a Grist document. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in a Grist document. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Grist. |
| [List Workspaces](actions/list-workspaces.md) | read | Finds workspaces in a Grist organization. |

