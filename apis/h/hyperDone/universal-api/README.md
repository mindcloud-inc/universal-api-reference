# <img src="https://images.mindcloud.co/apps/icons/hyper-done_1775838005987.png" alt="HyperDone logo" width="28" height="28"> HyperDone: Universal API

Plan tasks on calendar boards, automate workflows, and collaborate with teams

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hyperDone/latest
- **Category:** Productivity / Project Management
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hyperdone.com/
- **Vendor API docs:** https://help.hyperdone.com/public-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Board Info](actions/get-board-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperDone/actions/get-board-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Get Board Info](actions/get-board-info.md) | read |  |

### Board Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Members](actions/list-board-members.md) | read |  |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [List Columns](actions/list-columns.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |

