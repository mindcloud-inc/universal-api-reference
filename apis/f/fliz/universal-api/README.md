# <img src="https://images.mindcloud.co/apps/icons/favicon-app-fliz-ai-48x48_1778082825175.png" alt="Fliz logo" width="28" height="28"> Fliz: Universal API

Fliz is an AI video creation platform for generating, listing, retrieving, translating, and managing videos programmatically.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fliz/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fliz.ai/
- **Vendor API docs:** https://app.fliz.ai/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get video](actions/get-video.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliz/actions/get-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (6)

### Music

| Action | Operation | Description |
| --- | --- | --- |
| [List musics](actions/list-musics.md) | read | Retrieves available background music tracks from Fliz. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create video](actions/create-video.md) | create | Creates a new video in Fliz. |
| [Get video](actions/get-video.md) | read | Retrieves a video from your Fliz account. |
| [List videos](actions/list-videos.md) | read | Retrieves videos from your Fliz account. |
| [Translate video](actions/translate-video.md) | create | Creates a translated video in Fliz. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List voices](actions/list-voices.md) | read | Retrieves available text-to-speech voices from Fliz. |

