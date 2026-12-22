# <img src="https://images.mindcloud.co/apps/icons/images-15_1775842880367.png" alt="Fish Audio logo" width="28" height="28"> Fish Audio: Universal API

Fish Audio is an AI voice generation platform for text-to-speech, speech-to-text, and custom voice model management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fishAudio/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fish.audio
- **Vendor API docs:** https://docs.fish.audio/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Credit](actions/get-api-credit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fishAudio/actions/get-api-credit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model](actions/create-model.md) | create | Creates a new voice model in Fish Audio. |
| [Delete Model](actions/delete-model.md) | delete | Deletes an existing voice model from Fish Audio. |
| [Get Model](actions/get-model.md) | read | Finds a voice model in Fish Audio by ID. |
| [List Models](actions/list-models.md) | read | Retrieves voice models from Fish Audio. |
| [Update Model](actions/update-model.md) | update | Updates an existing voice model in Fish Audio. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Speech to Text](actions/speech-to-text.md) | create | Transcribes audio to text with Fish Audio. |
| [Text to Speech](actions/text-to-speech.md) | create | Converts text to speech with Fish Audio. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Credit](actions/get-api-credit.md) | read | Retrieves current API credit balance from Fish Audio. |
| [Get User Package](actions/get-user-package.md) | read | Retrieves current user package details from Fish Audio. |

