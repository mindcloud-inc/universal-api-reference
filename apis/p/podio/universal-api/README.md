# <img src="https://images.mindcloud.co/apps/icons/podio_1773167825091.png" alt="Podio logo" width="28" height="28"> Podio: Universal API

Manage workspaces, items, tasks, and collaboration in Podio

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/podio/latest
- **Category:** Productivity / Project Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://podio.com
- **Vendor API docs:** https://developers.podio.com/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Status](actions/get-user-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-user-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Get App](actions/get-app.md) | read | Retrieves an existing app from Podio. |
| [List Apps](actions/list-apps.md) | read | Retrieves a list of apps from Podio. |
| [List Apps by Space](actions/list-apps-by-space.md) | read | Retrieves apps in a Podio space. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Attach File](actions/attach-file.md) | create | Attaches a file to a Podio object. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment to Object](actions/add-comment-to-object.md) | create | Creates a comment on a Podio object. |
| [List Comments on Object](actions/list-comments-on-object.md) | read | Retrieves comments on a Podio object. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Podio. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item](actions/add-item.md) | create | Creates a new item in Podio. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing item from Podio. |
| [Filter Items](actions/filter-items.md) | read | Finds items in Podio using filters. |
| [Filter Items by View](actions/filter-items-by-view.md) | read | Finds items in a Podio view. |
| [Get Item](actions/get-item.md) | read | Retrieves an existing item from Podio. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Podio. |

### Item Values

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Values v2](actions/get-item-values-v2.md) | read | Retrieves item values from Podio. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search in Application v2](actions/search-in-application-v2.md) | read | Finds results in a Podio application. |
| [Search in Space v2](actions/search-in-space-v2.md) | read | Finds results in a Podio space. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read | Retrieves an existing space from Podio. |
| [List Top Spaces](actions/list-top-spaces.md) | read | Retrieves top spaces from Podio. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Task](actions/complete-task.md) | update | Marks an existing task complete in Podio. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Podio. |
| [Get Task](actions/get-task.md) | read | Retrieves an existing task from Podio. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Podio. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Podio. |

### User Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Status](actions/get-user-status.md) | read | Retrieves user status details from Podio. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Workspaces](actions/list-organization-workspaces.md) | read | Retrieves organization workspaces from Podio. |

