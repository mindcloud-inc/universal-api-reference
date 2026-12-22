# <img src="https://images.mindcloud.co/apps/icons/flowfast-logo_1775156526190.png" alt="FlowFast logo" width="28" height="28"> FlowFast: Universal API

FlowFast is a kanban-first project and work management platform for boards, columns, lanes, cards, comments, files, tags, and documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flowFast/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.flowfast.io
- **Vendor API docs:** https://apps.flowfast.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Spaces](actions/list-spaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowFast/actions/list-spaces/run" \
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
| [Create Board](actions/create-board.md) | create | Creates a new board in FlowFast. |
| [Get Board](actions/get-board.md) | read | Retrieves board details from FlowFast. |
| [List Space Boards](actions/list-space-boards.md) | read | Retrieves boards from a space in FlowFast. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Column](actions/create-column.md) | create | Creates a new column in FlowFast. |
| [Delete Column](actions/delete-column.md) | delete | Deletes an existing column from FlowFast. |
| [List Board Columns](actions/list-board-columns.md) | read | Retrieves columns from a board in FlowFast. |
| [Update Column](actions/update-column.md) | update | Updates an existing column in FlowFast. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card Comment](actions/create-card-comment.md) | create | Creates a new comment on a card in FlowFast. |
| [List Card Comments](actions/list-card-comments.md) | read | Retrieves comments from a card in FlowFast. |
| [Update Card Comment](actions/update-card-comment.md) | update | Updates an existing card comment in FlowFast. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in FlowFast. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from FlowFast. |
| [Get Document](actions/get-document.md) | read | Retrieves document details from FlowFast. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from FlowFast. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in FlowFast. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Card Files](actions/list-card-files.md) | read | Retrieves files from a card in FlowFast. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Lanes](actions/list-board-lanes.md) | read | Retrieves lanes from a board in FlowFast. |
| [Update Lane](actions/update-lane.md) | update | Updates an existing lane in FlowFast. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in FlowFast. |
| [List Card Tags](actions/list-card-tags.md) | read | Retrieves tags from a card in FlowFast. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from FlowFast. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a new card in FlowFast. |
| [Delete Card](actions/delete-card.md) | delete | Deletes an existing card from FlowFast. |
| [Get Card](actions/get-card.md) | read | Retrieves card details from FlowFast. |
| [List Cards](actions/list-cards.md) | read | Retrieves cards from FlowFast. |
| [List Space Cards](actions/list-space-cards.md) | read | Retrieves cards from a space in FlowFast. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in FlowFast. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from FlowFast. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read | Retrieves space details from FlowFast. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from FlowFast. |

