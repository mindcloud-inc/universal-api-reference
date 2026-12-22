# <img src="https://images.mindcloud.co/apps/icons/eleven-labs_1773238483397.png" alt="ElevenLabs logo" width="28" height="28"> ElevenLabs: Universal API

Create voices, generate speech, dub media, and transcribe audio

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/elevenLabs/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://elevenlabs.io
- **Vendor API docs:** https://elevenlabs.io/docs/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elevenLabs/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Dialogue Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dialogue](actions/create-dialogue.md) | create | Creates dialogue audio from text in ElevenLabs. |

### Dialogue Audio Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Stream Dialogue](actions/stream-dialogue.md) | create | Streams dialogue audio from text in ElevenLabs. |

### Forced Alignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Forced Alignment](actions/create-forced-alignment.md) | create | Creates forced alignment data from audio in ElevenLabs. |

### History Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get History Item](actions/get-history-item.md) | read | Retrieves a generated audio item from ElevenLabs. |
| [List Generated Items](actions/list-generated-items.md) | read | Retrieves previously generated audio from ElevenLabs. |

### Isolated Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Isolate Audio](actions/isolate-audio.md) | create | Removes background noise from audio in ElevenLabs. |

### Isolated Audio Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Stream Audio Isolation](actions/stream-audio-isolation.md) | create | Streams audio with background noise removed from ElevenLabs. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves a list of models from ElevenLabs. |

### Single Use Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Single Use Token](actions/create-single-use-token.md) | create | Creates a single-use token in ElevenLabs. |

### Sound Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sound Effect](actions/create-sound-effect.md) | create | Creates sound effect audio from text in ElevenLabs. |

### Speech Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Speech To Speech](actions/convert-speech-to-speech.md) | create | Transforms audio from one voice to another in ElevenLabs. |
| [Create Speech](actions/create-speech.md) | create | Creates speech audio from text in ElevenLabs. |

### Speech Audio Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Stream Speech](actions/stream-speech.md) | create | Streams speech audio from text in ElevenLabs. |
| [Stream Speech To Speech](actions/stream-speech-to-speech.md) | create | Streams audio transformed between voices in ElevenLabs. |

### Speech Timing

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speech with Timing](actions/create-speech-with-timing.md) | create | Creates speech audio with timestamps in ElevenLabs. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Subscription](actions/get-user-subscription.md) | read | Retrieves a user subscription from ElevenLabs. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcript](actions/create-transcript.md) | create | Creates a transcript from audio or video in ElevenLabs. |
| [Delete Transcript](actions/delete-transcript.md) | delete | Deletes an existing transcript from ElevenLabs. |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves a transcript from ElevenLabs. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from ElevenLabs. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voice](actions/get-voice.md) | read | Retrieves a voice from ElevenLabs. |
| [List Voices](actions/list-voices.md) | read | Retrieves a list of voices from ElevenLabs. |

### Voice Sample Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voice Sample Audio](actions/get-voice-sample-audio.md) | read | Retrieves voice sample audio from ElevenLabs. |

### Voice Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voice Settings](actions/get-voice-settings.md) | read | Retrieves voice settings from ElevenLabs. |

