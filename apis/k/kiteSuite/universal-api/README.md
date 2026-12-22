# <img src="https://images.mindcloud.co/apps/icons/kite-suite_1775491325172.png" alt="KiteSuite logo" width="28" height="28"> KiteSuite: Universal API

Plan projects, track tasks, collaborate, and automate workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kiteSuite/latest
- **Category:** Productivity / Project Management
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kitesuite.com/
- **Vendor API docs:** https://api.kitesuite.com/swagger/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspace Roles](actions/list-workspace-roles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/list-workspace-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Documents](actions/list-workspace-documents.md) | read | Retrieves workspace documents from KiteSuite. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in KiteSuite. |
| [List Project Lists](actions/list-project-lists.md) | read | Retrieves a list from KiteSuite by list ID. |
| [Update List](actions/update-list.md) | update | Updates an existing list in KiteSuite. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in KiteSuite. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from KiteSuite. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from KiteSuite. |
| [Get Project Data](actions/get-project-data.md) | read | Retrieves all project data from KiteSuite. |
| [Get Workspace Project Data](actions/get-workspace-project-data.md) | read | Retrieves projects, lists, sprints, and epics for a workspace in KiteSuite. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in KiteSuite. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Roles](actions/list-workspace-roles.md) | read | Retrieves workspace roles from KiteSuite. |
| [Update Workspace Role](actions/update-workspace-role.md) | update | Updates an existing workspace role in KiteSuite. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Move Task To List](actions/move-task-to-list.md) | update | Moves a task to another list in KiteSuite. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Member](actions/add-project-member.md) | create | Adds a member to a project in KiteSuite. |
| [Add Workspace Member](actions/add-workspace-member.md) | create | Adds a member to a workspace in KiteSuite. |
| [Get User](actions/get-user.md) | read | Retrieves a user from KiteSuite. |
| [List Workspace Users](actions/list-workspace-users.md) | read | Retrieves workspace users from KiteSuite. |
| [Update Project Member Role](actions/update-project-member-role.md) | update | Updates a project member role in KiteSuite. |
| [Update Workspace Member Role](actions/update-workspace-member-role.md) | update | Updates a workspace member role in KiteSuite. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from KiteSuite. |
| [List User Workspaces](actions/list-user-workspaces.md) | read | Retrieves a user's workspaces from KiteSuite. |
| [Search Workspace Data](actions/search-workspace-data.md) | read | Finds workspace data in KiteSuite by search query. |

