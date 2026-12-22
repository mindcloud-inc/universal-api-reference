# <img src="https://images.mindcloud.co/apps/icons/vercel-aigateway-chat-model_1775828060806.png" alt="Vercel AI Gateway Chat Model logo" width="28" height="28"> Vercel AI Gateway Chat Model: Universal API

Generate, embed, and inspect AI Gateway model activity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vercelAIGatewayChatModel/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vercel.com/ai-gateway
- **Vendor API docs:** https://vercel.com/docs/ai-gateway

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercelAIGatewayChatModel/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves AI Gateway credit balance and spend from Vercel. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model](actions/get-model.md) | read | Retrieves a specific model from Vercel AI Gateway. |
| [Get Model Endpoints](actions/get-model-endpoints.md) | read | Retrieves provider endpoints for a specific Vercel AI Gateway model. |
| [List Models](actions/list-models.md) | read | Retrieves available models from Vercel AI Gateway. |

