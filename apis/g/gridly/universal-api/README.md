# <img src="https://images.mindcloud.co/apps/icons/gridly_1776796749921.png" alt="Gridly logo" width="28" height="28"> Gridly: Universal API

Gridly is a localization and structured content platform for managing projects, databases, grids, views, records, glossaries, translation memories, automations, and delivery workflows through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gridly/latest
- **Category:** Website & App Building / CMS
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gridly.com
- **Vendor API docs:** https://www.gridly.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Branches

| Action | Operation | Description |
| --- | --- | --- |
| [Get Branch](actions/get-branch.md) | read | Retrieves a branch from Gridly by branch ID. |
| [List Branches](actions/list-branches.md) | read | Finds branches in Gridly by grid ID. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Column](actions/create-column.md) | create | Creates a new column in a Gridly view. |
| [Delete Column](actions/delete-column.md) | delete | Deletes an existing column from a Gridly view. |
| [Get Column](actions/get-column.md) | read | Retrieves a column from Gridly by column ID. |
| [Update Column](actions/update-column.md) | update | Updates an existing column in a Gridly view. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database](actions/get-database.md) | read | Retrieves a database from Gridly by database ID. |
| [List Databases](actions/list-databases.md) | read | Finds databases in your Gridly workspace. |

### Dependencies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dependency](actions/create-dependency.md) | create | Creates a new dependency in a Gridly view. |
| [Delete Dependency](actions/delete-dependency.md) | delete | Deletes an existing dependency from a Gridly view. |
| [Get Dependency](actions/get-dependency.md) | read | Retrieves a dependency from Gridly by dependency ID. |
| [List Dependencies](actions/list-dependencies.md) | read | Finds dependencies in a specific Gridly view. |
| [Update Dependency](actions/update-dependency.md) | update | Updates an existing dependency in a Gridly view. |

### Grid

| Action | Operation | Description |
| --- | --- | --- |
| [Create Grid](actions/create-grid.md) | create | Creates a new grid in Gridly. |
| [Delete Grid](actions/delete-grid.md) | delete | Deletes an existing grid from Gridly. |
| [Get Grid](actions/get-grid.md) | read | Retrieves a grid from Gridly by grid ID. |
| [List Grids](actions/list-grids.md) | read | Finds grids in Gridly by database ID. |
| [Update Grid](actions/update-grid.md) | update | Updates an existing grid in Gridly. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Gridly by project ID. |
| [List Projects](actions/list-projects.md) | read | Finds projects in your Gridly workspace. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Records](actions/list-records.md) | read | Finds records in a specific Gridly view. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Create View](actions/create-view.md) | create | Creates a new view in Gridly. |
| [Delete View](actions/delete-view.md) | delete | Deletes an existing view from Gridly. |
| [Get View](actions/get-view.md) | read | Retrieves a view from Gridly by view ID. |
| [List Views](actions/list-views.md) | read | Finds views in Gridly by grid or branch. |

