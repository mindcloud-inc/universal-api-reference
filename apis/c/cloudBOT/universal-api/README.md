# <img src="https://images.mindcloud.co/apps/icons/cloud-bot-icon-filled-256_1774639991536.png" alt="Cloud BOT logo" width="28" height="28"> Cloud BOT: Universal API

Cloud BOT is a fully cloud-based RPA service that records browser operations and exposes BOT execution, job, subscription, file, and contract APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudBOT/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.c-bot.pro/en/
- **Vendor API docs:** https://docs.c-bot.pro/en/api_reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contracts](actions/list-contracts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/list-contracts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Issue WS Token](actions/issue-ws-token.md) | read | Issues a WebSocket token in Cloud BOT. |
| [List Contracts](actions/list-contracts.md) | read | Retrieves contracts from Cloud BOT. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Cloud BOT. |
| [List Bot Jobs](actions/list-bot-jobs.md) | read | Retrieves bot jobs from Cloud BOT. |
| [Run Bot](actions/run-bot.md) | create | Creates a bot job in Cloud BOT. |
| [Suspend Job](actions/suspend-job.md) | delete | Deletes a job from Cloud BOT. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot Subscription](actions/create-bot-subscription.md) | create | Creates a bot subscription in Cloud BOT. |
| [Delete Bot Subscription](actions/delete-bot-subscription.md) | delete | Deletes a bot subscription from Cloud BOT. |
| [Export Bot Definition](actions/export-bot-definition.md) | read | Retrieves a bot definition from Cloud BOT. |
| [Get Bot Details](actions/get-bot-details.md) | read | Retrieves bot details from Cloud BOT. |
| [List Bot Subscriptions](actions/list-bot-subscriptions.md) | read | Retrieves bot subscriptions from Cloud BOT. |
| [List Bots](actions/list-bots.md) | read | Retrieves bots from Cloud BOT. |

