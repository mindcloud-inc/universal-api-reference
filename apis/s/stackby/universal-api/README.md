# <img src="https://images.mindcloud.co/apps/icons/stackby_1776107751929.png" alt="Stackby logo" width="28" height="28"> Stackby: Universal API

Use Stackby's public API to manage workspaces, stacks, tables, columns, views, files, and rows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stackby/latest
- **Category:** IT Operations / Database
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stackby.com/
- **Vendor API docs:** https://www.postman.com/lively-equinox-180638/stackby-s-public-workspace/documentation/d7webc7/stackby-extensive-developer-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackby/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List Stacks](actions/list-stacks.md) | read | Retrieves stacks from a Stackby workspace. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from a Stackby stack. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [List Columns](actions/list-columns.md) | read | Retrieves columns from a Stackby table. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Row](actions/create-row.md) | create | Creates a new row in a Stackby table. |
| [Create Rows Batch](actions/create-rows-batch.md) | create | Creates new rows in a Stackby table. |
| [Delete Row](actions/delete-row.md) | delete | Deletes an existing row from a Stackby table. |
| [Delete Rows Batch](actions/delete-rows-batch.md) | delete | Deletes existing rows from a Stackby table. |
| [Filter Rows](actions/filter-rows.md) | read | Finds rows in a Stackby table by filters. |
| [Get Rows By ID](actions/get-rows-by-id.md) | read | Retrieves Stackby rows by ID. |
| [List Rows](actions/list-rows.md) | read | Retrieves rows from a Stackby table. |
| [List Rows Latest](actions/list-rows-latest.md) | read | Retrieves recently changed rows from a Stackby table. |
| [Paginate Rows](actions/paginate-rows.md) | read | Retrieves paginated rows from a Stackby table. |
| [Sort Rows](actions/sort-rows.md) | read | Retrieves sorted rows from a Stackby table. |
| [Update Row](actions/update-row.md) | update | Updates an existing row in a Stackby table. |
| [Update Rows Batch](actions/update-rows-batch.md) | update | Updates existing rows in a Stackby table. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read | Retrieves views from a Stackby table. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Stackby. |

