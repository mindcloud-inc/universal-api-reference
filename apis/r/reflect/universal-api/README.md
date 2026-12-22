# <img src="https://images.mindcloud.co/apps/icons/reflect_1773693926126.png" alt="Reflect logo" width="28" height="28"> Reflect: Universal API

Capture notes, connect ideas, and organize thoughts in Reflect

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reflect/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://reflect.app
- **Vendor API docs:** https://reflect.academy/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reflect/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Books

| Action | Operation | Description |
| --- | --- | --- |
| [List Books](actions/list-books.md) | read | Retrieves books from a graph in Reflect. |

### Graphs

| Action | Operation | Description |
| --- | --- | --- |
| [List Graphs](actions/list-graphs.md) | read | Retrieves graphs from Reflect. |

### Links

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link](actions/create-link.md) | create | Creates a new link in a Reflect graph. |
| [List Links](actions/list-links.md) | read | Retrieves links from a graph in Reflect. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Append to Daily Note](actions/append-to-daily-note.md) | update | Appends text to a daily note in Reflect. |
| [Create Note](actions/create-note.md) | create | Creates a new note in Reflect. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Reflect. |

