# <img src="https://images.mindcloud.co/apps/icons/agenthostai_1775146963872.png" alt="Agenthost.ai logo" width="28" height="28"> Agenthost.ai: Universal API

Build and launch AI chatbots, tools, and connected apps

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agenthostai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.agenthost.ai
- **Vendor API docs:** https://docs.agenthost.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Message Limit](actions/get-user-message-limit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agenthostai/actions/get-user-message-limit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Subscription Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Plans](actions/list-available-plans.md) | read | Retrieves available subscription plans from Agenthost.ai. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Log In](actions/log-in.md) | create | Starts or completes Agenthost.ai login by email verification. |

### User Message Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Message Limit](actions/get-user-message-limit.md) | read | Retrieves a user's message limit from Agenthost.ai. |

