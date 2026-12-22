# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-04-03-at-14_1775235644824.png" alt="Audome logo" width="28" height="28"> Audome: Universal API

Audome is an audio collaboration and project management platform for producers, engineers, and clients, centralizing file delivery, feedback, and version tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/audome/latest
- **Category:** Productivity / Project Management
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://audome.com
- **Vendor API docs:** https://app.audome.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/audome/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Project](actions/create-client-project.md) | create |  |
| [Get Client Project](actions/get-client-project.md) | read |  |
| [List Client Projects](actions/list-client-projects.md) | read |  |
| [List Projects](actions/list-projects.md) | read | Retrieves project records from Audome. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag List](actions/create-tag-list.md) | create | Creates a new tag list in Audome. |
| [Delete Tag List](actions/delete-tag-list.md) | delete | Deletes an existing tag list from Audome. |
| [Get Tag List](actions/get-tag-list.md) | read | Retrieves one tag list from Audome. |
| [List Tag Lists](actions/list-tag-lists.md) | read | Retrieves tag list records from Audome. |
| [Update Tag List](actions/update-tag-list.md) | update | Updates an existing tag list in Audome. |

