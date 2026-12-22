# <img src="https://images.mindcloud.co/apps/icons/id-mfq-a1sad-logos_1775851254409.jpeg" alt="Extruct AI logo" width="28" height="28"> Extruct AI: Universal API

Company discovery and research platform for finding, enriching, and evaluating companies.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/extructAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.extruct.ai
- **Vendor API docs:** https://docs.extruct.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Find Similar Companies](actions/find-similar-companies.md) | read | Finds similar companies in Extruct AI. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Extruct AI. |

### Discovery Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Discovery Task](actions/create-discovery-task.md) | create | Creates a discovery task in Extruct AI. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Healthcheck](actions/healthcheck.md) | read | Retrieves API health status from Extruct AI. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Table](actions/clone-table.md) | create | Clones a table in Extruct AI. |
| [Create Table](actions/create-table.md) | create | Creates a table in Extruct AI. |
| [Delete Table](actions/delete-table.md) | delete | Deletes a table from Extruct AI. |
| [Get Table](actions/get-table.md) | read | Retrieves a table from Extruct AI. |
| [Get Table Data](actions/get-table-data.md) | read | Retrieves table data from Extruct AI. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from Extruct AI. |
| [Update Table](actions/update-table.md) | update | Updates a table in Extruct AI. |

### Table Column

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table Columns](actions/create-table-columns.md) | create | Creates table columns in Extruct AI. |
| [Delete Table Column](actions/delete-table-column.md) | delete | Deletes a table column from Extruct AI. |
| [Update Table Column](actions/update-table-column.md) | update | Updates a table column in Extruct AI. |

### Table Row

| Action | Operation | Description |
| --- | --- | --- |
| [Add Input Data](actions/add-input-data.md) | create | Adds input data rows to a table in Extruct AI. |
| [Delete Table Rows](actions/delete-table-rows.md) | delete | Deletes table rows from Extruct AI. |
| [Get Row Data](actions/get-row-data.md) | read | Retrieves table row data from Extruct AI. |
| [Update Table Rows](actions/update-table-rows.md) | update | Updates table rows in Extruct AI. |

### Table Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Enrichment](actions/run-enrichment.md) | create | Runs enrichment on a table in Extruct AI. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discovery Task](actions/get-discovery-task.md) | read | Retrieves a discovery task from Extruct AI. |
| [Get Discovery Task Results](actions/get-discovery-task-results.md) | read | Retrieves discovery task results from Extruct AI. |
| [List Discovery Tasks](actions/list-discovery-tasks.md) | read | Retrieves discovery tasks from Extruct AI. |
| [Resume Discovery Task](actions/resume-discovery-task.md) | update | Resumes a discovery task in Extruct AI. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the authenticated user from Extruct AI. |

