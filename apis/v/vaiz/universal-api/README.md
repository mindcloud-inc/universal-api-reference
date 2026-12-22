# <img src="https://images.mindcloud.co/apps/icons/vaiz_1775067180548.png" alt="Vaiz logo" width="28" height="28"> Vaiz: Universal API

Project management workspace for boards, tasks, milestones, documents, comments, members, and related planning data in Vaiz.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vaiz/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vaiz.com
- **Vendor API docs:** https://docs-python-sdk.vaiz.com/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vaiz/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Board](actions/get-board.md) | read | Retrieves a board record from Vaiz. |
| [List Boards](actions/list-boards.md) | read | Retrieves all board records from Vaiz. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Vaiz. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from Vaiz. |
| [List Comments](actions/list-comments.md) | read | Retrieves all comment records from Vaiz. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in Vaiz. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Append Document](actions/append-document.md) | update | Appends content to an existing document in Vaiz. |
| [Append JSON Document](actions/append-json-document.md) | update | Appends JSON content to an existing document in Vaiz. |
| [Create Document](actions/create-document.md) | create | Creates a new document in Vaiz. |
| [Get JSON Document](actions/get-json-document.md) | read | Retrieves a document structure in JSON from Vaiz. |
| [List Documents](actions/list-documents.md) | read | Retrieves all document records from Vaiz. |
| [Replace Document](actions/replace-document.md) | update | Replaces existing document content in Vaiz. |
| [Replace JSON Document](actions/replace-json-document.md) | update | Replaces a JSON document structure in Vaiz. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Vaiz. |

### Milestones

| Action | Operation | Description |
| --- | --- | --- |
| [Create Milestone](actions/create-milestone.md) | create | Creates a new milestone in Vaiz. |
| [Get Milestone](actions/get-milestone.md) | read | Retrieves a milestone record from Vaiz. |
| [List Milestones](actions/list-milestones.md) | read | Retrieves all milestone records from Vaiz. |
| [Toggle Milestone](actions/toggle-milestone.md) | update | Updates a milestone status in Vaiz. |
| [Update Milestone](actions/update-milestone.md) | update | Updates an existing milestone in Vaiz. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project record from Vaiz. |
| [List Projects](actions/list-projects.md) | read | Retrieves all project records from Vaiz. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [Add Reaction](actions/add-reaction.md) | create | Adds a reaction to a comment in Vaiz. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Vaiz. |
| [Get Task](actions/get-task.md) | read | Retrieves a task record from Vaiz. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all task records from Vaiz. |
| [Move Tasks](actions/move-tasks.md) | update | Moves existing tasks between stages in Vaiz. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Vaiz. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves the authenticated user profile from Vaiz. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Members](actions/list-space-members.md) | read | Retrieves all members in a Vaiz space. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read | Retrieves the current space from Vaiz. |

