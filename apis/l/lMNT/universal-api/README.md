# <img src="https://images.mindcloud.co/apps/icons/icon-1_1776706148368.png" alt="LMNT logo" width="28" height="28"> LMNT: Universal API

Generate low-latency AI speech, voice clones, and real-time text-to-speech with LMNT.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lMNT/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lmnt.com
- **Vendor API docs:** https://docs.lmnt.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Account Info](actions/account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Account Info](actions/account-info.md) | read | Retrieves your account details from LMNT. |

### Speech

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Speech (Bytes)](actions/generate-speech-bytes.md) | create | Creates streaming speech audio from text in LMNT. |
| [Generate Speech (Detailed)](actions/generate-speech-detailed.md) | create | Creates timestamped speech output from text in LMNT. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voice](actions/create-voice.md) | create | Creates a new voice in LMNT. |
| [Delete Voice](actions/delete-voice.md) | delete | Deletes an existing voice from LMNT. |
| [List Voices](actions/list-voices.md) | read | Retrieves a list of available voices from LMNT. |
| [Update Voice](actions/update-voice.md) | update | Updates an existing voice in LMNT. |
| [Voice Info](actions/voice-info.md) | read | Retrieves details for a specific voice from LMNT. |

