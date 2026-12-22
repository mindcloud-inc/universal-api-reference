# <img src="https://images.mindcloud.co/apps/icons/voicemaker-icon_1776352476133.png" alt="Voicemaker logo" width="28" height="28"> Voicemaker: Universal API

Voicemaker provides text-to-speech, VoxFX voice effects, voice cloning, speech-to-speech conversion, and speech-to-text APIs for generating and transforming audio.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voicemaker/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://voicemaker.in
- **Vendor API docs:** https://developer.voicemaker.in/apidocs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List VoxFX Effects](actions/list-vox-fx-effects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-vox-fx-effects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription](actions/create-transcription.md) | create | Creates a transcription from audio in Voicemaker. |
| [Get Transcription](actions/get-transcription.md) | read | Retrieves a single transcription from Voicemaker. |
| [List Transcription Files](actions/list-transcription-files.md) | read | Retrieves all transcription files from Voicemaker. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voice Clone](actions/create-voice-clone.md) | create | Creates a new voice clone in Voicemaker. |
| [Delete Voice Clone](actions/delete-voice-clone.md) | delete | Deletes an existing voice clone from Voicemaker. |
| [Get Voice Clone](actions/get-voice-clone.md) | read | Retrieves a single voice clone from Voicemaker. |
| [List Voice Clones](actions/list-voice-clones.md) | read | Retrieves all voice clones from Voicemaker. |
| [List Voices](actions/list-voices.md) | read | Retrieves all available voices from Voicemaker. |
| [Update Voice Clone](actions/update-voice-clone.md) | update | Updates an existing voice clone in Voicemaker. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Speech to Speech](actions/convert-speech-to-speech.md) | create | Creates converted speech from uploaded audio in Voicemaker. |
| [Generate TTS](actions/generate-tts.md) | create | Creates synthesized speech from text in Voicemaker. |
| [Generate TTS with VoxFX](actions/generate-tts-with-vox-fx.md) | create | Creates synthesized speech with VoxFX in Voicemaker. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List VoxFX Effects](actions/list-vox-fx-effects.md) | read | Retrieves available VoxFX effects from Voicemaker. |

