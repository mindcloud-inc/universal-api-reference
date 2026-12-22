# <img src="https://images.mindcloud.co/apps/icons/clip-path-group-2_1781888917815.png" alt="D-Tools SI logo" width="28" height="28"> D-Tools SI: Universal API

D-Tools SI through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dToolsSI/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://api.d-tools.com/si/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Client Info](actions/list-client-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dToolsSI/actions/list-client-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Projects](actions/archive-projects.md) | update |  |
| [Get Partial Project by Id](actions/get-partial-project.md) | read |  |
| [Get Project by Id](actions/get-project.md) | read |  |
| [List Client Info](actions/list-client-info.md) | read | Get clients published by a SI user. |
| [Publish Projects](actions/publish-projects.md) | create |  |
| [Update Project](actions/update-project.md) | update |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscribed Projects](actions/list-subscribed-projects.md) | read |  |

