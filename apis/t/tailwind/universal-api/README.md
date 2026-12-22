# <img src="https://images.mindcloud.co/apps/icons/tailwind-icon_1776455032810.png" alt="Tailwind logo" width="28" height="28"> Tailwind: Universal API

Tailwind lets you manage Pinterest publishing through Tailwind by listing connected accounts, browsing boards and smart schedule timeslots, and creating, scheduling, reviewing, or deleting posts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tailwind/latest
- **Category:** Marketing / Social Media
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tailwindapp.com
- **Vendor API docs:** https://api-docs.tailwind.ai/getting-started/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tailwind/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves Pinterest accounts from Tailwind. |

### Board Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Lists](actions/list-board-lists.md) | read | Retrieves board lists from Tailwind. |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [List Boards](actions/list-boards.md) | read | Retrieves boards from Tailwind. |

### Health Status

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves Tailwind API health status. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in Tailwind. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from Tailwind. |
| [Get Post](actions/get-post.md) | read | Retrieves a post from Tailwind. |
| [Schedule Post](actions/schedule-post.md) | update | Schedules an existing post in Tailwind. |

### Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Tailwind. |

### Timeslots

| Action | Operation | Description |
| --- | --- | --- |
| [List Timeslots](actions/list-timeslots.md) | read | Retrieves publishing timeslots from Tailwind. |

