# <img src="https://images.mindcloud.co/apps/icons/deep-seek_1771964791170.png" alt="DeepSeek logo" width="28" height="28"> DeepSeek: Universal API

Generate text, reason through prompts, and build with DeepSeek models.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deepSeek/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.deepseek.com
- **Vendor API docs:** https://api-docs.deepseek.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepSeek/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Chat Completions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create |  |
| [Create Chat Prefix Completion (Beta)](actions/create-chat-prefix-completion-beta.md) | create |  |

### Fim Completions

| Action | Operation | Description |
| --- | --- | --- |
| [Create FIM Completion (Beta)](actions/create-fim-completion-beta.md) | create |  |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read |  |

### User Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Balance](actions/get-user-balance.md) | read |  |

