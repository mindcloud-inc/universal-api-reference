# <img src="https://images.mindcloud.co/apps/icons/apps_1775232873503.png" alt="Zoho Sprints logo" width="28" height="28"> Zoho Sprints: Universal API

Manage Zoho Sprints workspaces, projects, sprints, items, comments, attachments, and workflow status through the official Zoho Sprints API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoSprints/latest
- **Category:** Productivity / Project Management
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sprints.zoho.com/
- **Vendor API docs:** https://sprints.zoho.com/apidoc.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item Attachments](actions/add-item-attachments.md) | create | Adds attachments to an item in Zoho Sprints. |

### Item Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Types](actions/list-item-types.md) | read | Retrieves item types from Zoho Sprints. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in Zoho Sprints. |
| [Get Item Details](actions/get-item-details.md) | read | Retrieves item details from Zoho Sprints. |
| [List Items](actions/list-items.md) | read | Retrieves items from Zoho Sprints. |
| [Move Item](actions/move-item.md) | update | Moves items to another sprint in Zoho Sprints. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Zoho Sprints. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Zoho Sprints. |
| [Get Project Backlog](actions/get-project-backlog.md) | read | Retrieves a project backlog from Zoho Sprints. |
| [Get Project Details](actions/get-project-details.md) | read | Retrieves project details from Zoho Sprints. |
| [Get Project Status](actions/get-project-status.md) | read | Retrieves project item statuses from Zoho Sprints. |
| [List Project Priorities](actions/list-project-priorities.md) | read | Retrieves project priorities from Zoho Sprints. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Zoho Sprints. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Zoho Sprints. |

### Sprint

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Sprint](actions/complete-sprint.md) | update | Completes an existing sprint in Zoho Sprints. |
| [Create Sprint](actions/create-sprint.md) | create | Creates a new sprint in Zoho Sprints. |
| [Get Sprint Details](actions/get-sprint-details.md) | read | Retrieves sprint details from Zoho Sprints. |
| [List Sprints](actions/list-sprints.md) | read | Retrieves sprints from Zoho Sprints. |
| [Start Sprint](actions/start-sprint.md) | update | Starts an existing sprint in Zoho Sprints. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Zoho Sprints. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Users](actions/list-workspace-users.md) | read | Retrieves workspace users from Zoho Sprints. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Settings](actions/get-workspace-settings.md) | read | Retrieves workspace settings from Zoho Sprints. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Zoho Sprints. |

