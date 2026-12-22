# <img src="https://images.mindcloud.co/apps/icons/uberduck-icon-512_1776260804431.png" alt="Uberduck logo" width="28" height="28"> Uberduck: Universal API

Generate text-to-speech audio, list voices, clone voices, and list speech models with the Uberduck API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uberduck/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.uberduck.ai
- **Vendor API docs:** https://docs.uberduck.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Models](actions/get-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uberduck/actions/get-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Models](actions/get-models.md) | read | Retrieves available TTS models from Uberduck. |
| [Instant Voice Clone](actions/instant-voice-clone.md) | create | Creates a zero-shot voice in Uberduck. |
| [List Voices](actions/list-voices.md) | read | Retrieves available voice options from Uberduck. |
| [Text To Speech](actions/text-to-speech.md) | create | Creates speech audio in Uberduck from input text. |

