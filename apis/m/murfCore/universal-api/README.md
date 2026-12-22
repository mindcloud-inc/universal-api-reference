# <img src="https://images.mindcloud.co/apps/icons/murf-core_1774301510072.png" alt="Murf Core logo" width="28" height="28"> Murf Core: Universal API

Generate speech, transform audio, translate text, and manage voices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/murfCore/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://murf.ai
- **Vendor API docs:** https://murf.ai/api/docs/introduction/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Voices](actions/list-voices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/murfCore/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Speech

| Action | Operation | Description |
| --- | --- | --- |
| [Synthesize Speech](actions/synthesize-speech.md) | create | Synthesizes speech from text in Murf Core. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Text](actions/translate-text.md) | create | Translates text into another language with Murf Core. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List Voices](actions/list-voices.md) | read | Retrieves available voices from Murf Core. |

### Voice Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Voice Changer](actions/voice-changer.md) | create | Converts audio to another voice with Murf Core. |

