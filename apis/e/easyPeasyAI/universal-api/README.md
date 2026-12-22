# <img src="https://images.mindcloud.co/apps/icons/easy-peasy-ai_1774543461771.png" alt="Easy-Peasy.AI logo" width="28" height="28"> Easy-Peasy.AI: Universal API

All-in-one AI platform for text generation, image generation, video generation, transcription, text-to-speech, sound effects, chat completions, and bot conversations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyPeasyAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://easy-peasy.ai
- **Vendor API docs:** https://docs.easy-peasy.ai

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Presets](actions/list-presets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/list-presets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Chat Completions](actions/chat-completions.md) | create | Creates a chat completion in Easy-Peasy.AI. |

### Sound

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Sound Effect](actions/generate-sound-effect.md) | create | Generates a sound effect in Easy-Peasy.AI. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Presets](actions/list-presets.md) | read | Retrieves text generation presets from Easy-Peasy.AI. |

### Text

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Text](actions/generate-text.md) | create | Generates text in Easy-Peasy.AI from a preset. |
| [Generate Text-to-Speech](actions/generate-text-to-speech.md) | create | Generates speech audio in Easy-Peasy.AI from text. |

### Tts

| Action | Operation | Description |
| --- | --- | --- |
| [Get TTS Configuration](actions/get-tts-configuration.md) | read | Retrieves TTS voice configuration from Easy-Peasy.AI. |
| [Get TTS Voices](actions/get-tts-voices.md) | read | Retrieves TTS voices from Easy-Peasy.AI. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Talking Video](actions/generate-talking-video.md) | create | Generates a talking video in Easy-Peasy.AI. |

