# <img src="https://images.mindcloud.co/apps/icons/zoho-analytics_1773674249190.png" alt="Zoho Analytics logo" width="28" height="28"> Zoho Analytics: Universal API

Manage Zoho Analytics workspaces, views, tables, and data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoAnalytics/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/analytics
- **Vendor API docs:** https://www.zoho.com/analytics/api/v2/introduction.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from a Zoho Analytics workspace. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves available organizations from Zoho Analytics. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Create Report](actions/create-report.md) | create | Creates a report in Zoho Analytics. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Row](actions/add-row.md) | create | Creates a row in a Zoho Analytics table. |
| [Create Export Job From SQL](actions/create-export-job-from-sql.md) | read | Creates a SQL export job in Zoho Analytics. |
| [Create Import Job For Existing Table](actions/create-import-job-for-existing-table.md) | create | Creates an import job for a Zoho Analytics table. |
| [Create Query Table](actions/create-query-table.md) | create | Creates a query table in Zoho Analytics. |
| [Create Table](actions/create-table.md) | create | Creates a table in Zoho Analytics. |
| [Delete Rows](actions/delete-rows.md) | delete | Deletes rows from a Zoho Analytics table. |
| [Download Exported Data](actions/download-exported-data.md) | read | Downloads exported data from Zoho Analytics. |
| [Export View Data](actions/export-view-data.md) | read | Exports view data from Zoho Analytics. |
| [Get Export Job Details](actions/get-export-job-details.md) | read | Retrieves export job details from Zoho Analytics. |
| [Get Import Job Details](actions/get-import-job-details.md) | read | Retrieves import job details from Zoho Analytics. |
| [Get Meta Details](actions/get-meta-details.md) | read | Retrieves workspace or view details from Zoho Analytics. |
| [Import Data Into Existing Table](actions/import-data-into-existing-table.md) | create | Imports data into an existing Zoho Analytics table. |
| [Update Rows](actions/update-rows.md) | update | Updates rows in a Zoho Analytics table. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [Get View](actions/get-view.md) | read | Retrieves a view from Zoho Analytics by ID. |
| [List Recent Views](actions/list-recent-views.md) | read | Retrieves recently accessed views from Zoho Analytics. |
| [List Views](actions/list-views.md) | read | Retrieves views from a Zoho Analytics workspace. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Delete View](actions/delete-view.md) | delete | Deletes a view from Zoho Analytics. |
| [Rename View](actions/rename-view.md) | update | Renames a view in Zoho Analytics. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Zoho Analytics by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves accessible workspaces from Zoho Analytics. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a workspace in Zoho Analytics. |

