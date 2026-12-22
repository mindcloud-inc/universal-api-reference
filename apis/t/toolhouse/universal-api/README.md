# <img src="https://images.mindcloud.co/apps/icons/toolhouse_1774904105191.png" alt="Toolhouse logo" width="28" height="28"> Toolhouse: Universal API

Build, run, and manage Toolhouse AI agents and agent runs through the Toolhouse API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/toolhouse/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://toolhouse.ai
- **Vendor API docs:** https://docs.toolhouse.ai/toolhouse/agent-workers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agent Runs](actions/list-agent-runs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toolhouse/actions/list-agent-runs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create |  |
| [Delete Schedule](actions/delete-schedule.md) | delete |  |
| [Get Schedule](actions/get-schedule.md) | read |  |
| [List Schedules](actions/list-schedules.md) | read |  |
| [Update Schedule](actions/update-schedule.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Continue Agent Run](actions/continue-agent-run.md) | update |  |
| [Convert Text to Cron](actions/convert-text-to-cron.md) | read |  |
| [Create Agent Run](actions/create-agent-run.md) | create |  |
| [Get Agent Run](actions/get-agent-run.md) | read |  |
| [List Agent Runs](actions/list-agent-runs.md) | read |  |

