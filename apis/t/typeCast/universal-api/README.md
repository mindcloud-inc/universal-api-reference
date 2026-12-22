# <img src="https://images.mindcloud.co/apps/icons/type-cast_1775750026252.png" alt="TypeCast logo" width="28" height="28"> TypeCast: Universal API

Generate speech, stream audio, and inspect TypeCast voices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/typeCast/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://typecast.ai
- **Vendor API docs:** https://typecast.ai/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Subscription](actions/get-subscription.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/get-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Audio File

| Action | Operation | Description |
| --- | --- | --- |
| [Streaming Text To Speech](actions/streaming-text-to-speech.md) | create | Creates streaming speech audio in TypeCast. |
| [Text To Speech](actions/text-to-speech.md) | create | Creates a speech audio file in TypeCast. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves current subscription details from TypeCast. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voice Details](actions/get-voice-details.md) | read | Retrieves details for a specific voice from TypeCast. |
| [List Voices](actions/list-voices.md) | read | Retrieves available voices from TypeCast. |

