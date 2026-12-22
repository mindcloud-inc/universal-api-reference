# <img src="https://images.mindcloud.co/apps/icons/favicon-aistudio-yandex-ru-48x48_1776947206362.png" alt="YandexGPT logo" width="28" height="28"> YandexGPT: Universal API

Use Yandex AI Studio to list available models and call YandexGPT through Yandex Cloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yandexGPT/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://aistudio.yandex.ru/en
- **Vendor API docs:** https://aistudio.yandex.ru/docs/en/ai-studio/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yandexGPT/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model](actions/get-model.md) | read |  |
| [List Models](actions/list-models.md) | read | Lists available AI Studio models in YandexGPT. |

