# <img src="https://images.mindcloud.co/apps/icons/verbatik_1775746321305.png" alt="Verbatik logo" width="28" height="28"> Verbatik: Universal API

Generate speech, clone voices, and create music

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/verbatik/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://verbatik.com
- **Vendor API docs:** https://docs.verbatik.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Voices](actions/list-voices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verbatik/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Audio File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Audio](actions/upload-audio.md) | create | Uploads audio for Verbatik voice cloning. |

### Custom Voice Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Voice Speech](actions/create-custom-voice-speech.md) | create | Creates speech from a cloned voice in Verbatik. |

### Designed Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voice Design](actions/create-voice-design.md) | create | Creates a designed voice in Verbatik. |

### Music Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Create Music](actions/create-music.md) | create | Creates music audio from text in Verbatik. |

### Speech Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speech](actions/create-speech.md) | create | Creates speech audio from text in Verbatik. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List My Voices](actions/list-my-voices.md) | read | Retrieves your cloned voices from Verbatik. |
| [List Voices](actions/list-voices.md) | read | Retrieves a list of voices from Verbatik. |

### Voice Clone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voice Clone](actions/create-voice-clone.md) | create | Creates a cloned voice in Verbatik. |

