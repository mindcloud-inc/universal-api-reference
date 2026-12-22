# <img src="https://images.mindcloud.co/apps/icons/hume-ai_1782742979963.png" alt="Hume AI logo" width="28" height="28"> Hume AI: Universal API

Generate speech, build voice agents, and manage voice assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/humeAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hume.ai/
- **Vendor API docs:** https://dev.hume.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Configs](actions/list-configs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humeAI/actions/list-configs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Config

| Action | Operation | Description |
| --- | --- | --- |
| [Create Config](actions/create-config.md) | create | Creates a new EVI config in Hume AI. |
| [Delete Config](actions/delete-config.md) | delete | Deletes an existing EVI config from Hume AI. |
| [Get Config](actions/get-config.md) | read |  |
| [List Configs](actions/list-configs.md) | read | Retrieves EVI configs from Hume AI. |
| [Update Config](actions/update-config.md) | update |  |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prompt](actions/create-prompt.md) | create | Creates a new EVI prompt in Hume AI. |
| [Delete Prompt](actions/delete-prompt.md) | delete | Deletes an existing EVI prompt from Hume AI. |
| [Get Prompt](actions/get-prompt.md) | read |  |
| [List Prompts](actions/list-prompts.md) | read | Retrieves EVI prompts from Hume AI. |
| [Update Prompt](actions/update-prompt.md) | update |  |

### Speech

| Action | Operation | Description |
| --- | --- | --- |
| [Stream Speech File](actions/stream-speech-file.md) | create | Streams synthesized speech from Hume AI as an audio file. |
| [Stream Speech JSON](actions/stream-speech-json.md) | create | Streams synthesized speech from Hume AI as JSON. |
| [Synthesize Speech File](actions/synthesize-speech-file.md) | create | Synthesizes speech in Hume AI and returns an audio file. |
| [Synthesize Speech JSON](actions/synthesize-speech-json.md) | create | Synthesizes speech in Hume AI and returns JSON audio. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tool](actions/create-tool.md) | create | Creates a new EVI tool in Hume AI. |
| [Delete Tool](actions/delete-tool.md) | delete | Deletes an existing EVI tool from Hume AI. |
| [Get Tool](actions/get-tool.md) | read |  |
| [List Tools](actions/list-tools.md) | read | Retrieves EVI tools from Hume AI. |
| [Update Tool](actions/update-tool.md) | update |  |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Voice File](actions/convert-voice-file.md) | create | Converts uploaded audio in Hume AI and returns a streamed audio file. |
| [Convert Voice JSON](actions/convert-voice-json.md) | create | Converts uploaded audio in Hume AI and returns streamed JSON. |
| [Create Voice](actions/create-voice.md) | create | Creates a custom voice in Hume AI. |
| [Delete Voice](actions/delete-voice.md) | delete | Deletes an existing custom voice from Hume AI. |
| [List Voices](actions/list-voices.md) | read | Retrieves voices from Hume AI. |

