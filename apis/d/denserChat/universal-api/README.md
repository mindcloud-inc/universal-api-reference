# <img src="https://images.mindcloud.co/apps/icons/denser-chat_1775591438271.png" alt="DenserChat logo" width="28" height="28"> DenserChat: Universal API

Query DenserChat chatbots over REST from custom apps, internal tools, and automations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/denserChat/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://denser.ai
- **Vendor API docs:** https://docs.denser.ai/docs/api/quick-start/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Chatbot](actions/query-chatbot.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/denserChat/actions/query-chatbot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "question": "What are the pricing options for denserbot?"
  }
}'
```

## Actions (1)

### Chatbot Response

| Action | Operation | Description |
| --- | --- | --- |
| [Query Chatbot](actions/query-chatbot.md) | read | Retrieves a chatbot answer from DenserChat. |

