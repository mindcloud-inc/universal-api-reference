# <img src="https://images.mindcloud.co/apps/icons/xano-icon-square_1775763658508.png" alt="Xano logo" width="28" height="28"> Xano: Universal API

Manage Xano metadata resources including workspaces, API groups, APIs, branches, tables, content, files, functions, tasks, tenants, and related administrative surfaces through the Xano Metadata API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xano/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://xano.com
- **Vendor API docs:** https://docs.xano.com/xano-features/metadata-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xano/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Branches

| Action | Operation | Description |
| --- | --- | --- |
| [Create Branch](actions/create-branch.md) | create | Creates a new branch in a Xano workspace. |
| [Delete Branch](actions/delete-branch.md) | delete | Deletes an existing branch from Xano. |
| [Get Branch](actions/get-branch.md) | read | Retrieves a branch from Xano by label. |
| [List Branches](actions/list-branches.md) | read | Finds branches in a Xano workspace. |
| [Set Live Branch](actions/set-live-branch.md) | update | Sets a branch as live in Xano. |
| [Update Branch](actions/update-branch.md) | update | Updates an existing branch in Xano. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a new table in a Xano workspace. |
| [Delete Table](actions/delete-table.md) | delete | Deletes an existing table from Xano. |
| [Get Table](actions/get-table.md) | read | Retrieves a table from Xano by ID. |
| [List Tables](actions/list-tables.md) | read | Finds tables in a Xano workspace. |
| [Update Table](actions/update-table.md) | update | Updates an existing table in Xano. |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create API](actions/create-api.md) | create | Creates a new API endpoint in Xano. |
| [Delete API](actions/delete-api.md) | delete | Deletes an existing API endpoint from Xano. |
| [Get API](actions/get-api.md) | read | Retrieves an API endpoint from Xano by ID. |
| [Get API Group OpenAPI](actions/get-api-group-openapi.md) | read | Retrieves an OpenAPI specification for a Xano API group. |
| [Get API OpenAPI](actions/get-api-openapi.md) | read | Retrieves an OpenAPI specification for a Xano API endpoint. |
| [List APIs](actions/list-apis.md) | read | Finds API endpoints in a Xano API group. |
| [Update API](actions/update-api.md) | update | Updates an existing API endpoint in Xano. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Group](actions/create-api-group.md) | create | Creates a new API group in a Xano workspace. |
| [Delete API Group](actions/delete-api-group.md) | delete | Deletes an existing API group from Xano. |
| [Get API Group](actions/get-api-group.md) | read | Retrieves an API group from Xano by ID. |
| [List API Groups](actions/list-api-groups.md) | read | Finds API groups in a Xano workspace. |
| [Update API Group](actions/update-api-group.md) | update | Updates an existing API group in Xano. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table Record](actions/create-table-record.md) | create | Creates a new record in a Xano table. |
| [Delete Table Record](actions/delete-table-record.md) | delete | Deletes an existing record from a Xano table. |
| [Get Table Record](actions/get-table-record.md) | read | Retrieves a record from a Xano table by ID. |
| [List Table Records](actions/list-table-records.md) | read | Finds records in a Xano table. |
| [Search Table Records](actions/search-table-records.md) | read | Finds records in a Xano table by search filters. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Xano. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Xano. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from Xano. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Xano by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Finds workspaces in Xano. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in Xano. |

