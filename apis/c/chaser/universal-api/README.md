# <img src="https://images.mindcloud.co/apps/icons/unnamed-10_1774869646537.png" alt="Chaser logo" width="28" height="28"> Chaser: Universal API

Chaser manages Slack-scoped task lists for the connected workspace, exposing task retrieval and later task CRUD/command workflows through the Chaser task API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chaser/latest
- **Category:** Communication / Team Messaging
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://appsmindcloud.slack.com
- **Vendor API docs:** https://www.trychaser.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chaser/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Chaser. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Chaser. |

