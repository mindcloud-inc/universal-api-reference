# <img src="https://images.mindcloud.co/apps/icons/images-8_1774442132031.png" alt="Runway logo" width="28" height="28"> Runway: Universal API

Generate videos and characters with Runway AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/runway/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://runwayml.com/
- **Vendor API docs:** https://docs.dev.runwayml.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization Information](actions/get-organization-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runway/actions/get-organization-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Avatar](actions/create-avatar.md) | create | Creates an avatar in Runway. |
| [Delete Avatar](actions/delete-avatar.md) | delete | Deletes an avatar from Runway. |
| [Get Avatar](actions/get-avatar.md) | read | Retrieves an avatar from Runway. |
| [List Avatars](actions/list-avatars.md) | read | Retrieves avatars from Runway. |
| [Update Avatar](actions/update-avatar.md) | update | Updates an avatar in Runway. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a document in Runway. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Runway. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Runway. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Runway. |
| [Update Document](actions/update-document.md) | update | Updates a document in Runway. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Information](actions/get-organization-information.md) | read | Retrieves organization information from Runway. |

### Organizationusage

| Action | Operation | Description |
| --- | --- | --- |
| [Query Credit Usage](actions/query-credit-usage.md) | read | Retrieves organization credit usage from Runway. |

### Realtimesession

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Realtime Session](actions/cancel-realtime-session.md) | delete | Cancels a realtime session in Runway. |
| [Create Realtime Session](actions/create-realtime-session.md) | create | Creates a realtime session in Runway. |
| [Get Realtime Session](actions/get-realtime-session.md) | read | Retrieves a realtime session from Runway. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Or Delete Task](actions/cancel-or-delete-task.md) | delete | Cancels or deletes a task in Runway. |
| [Control A Character](actions/control-a-character.md) | create | Creates a character performance task in Runway. |
| [Generate Sound Effects](actions/generate-sound-effects.md) | create | Creates a sound effect generation task in Runway. |
| [Get Task Detail](actions/get-task-detail.md) | read | Retrieves task details from Runway. |
| [Image To Video](actions/image-to-video.md) | create | Creates a video generation task from an image in Runway. |
| [Speech To Speech](actions/speech-to-speech.md) | create | Creates a speech-to-speech generation task in Runway. |
| [Text Or Image To Image](actions/text-or-image-to-image.md) | create | Creates an image generation task from text or images in Runway. |
| [Text To Speech](actions/text-to-speech.md) | create | Creates a text-to-speech generation task in Runway. |
| [Text To Video](actions/text-to-video.md) | create | Creates a video generation task from text in Runway. |
| [Video To Video](actions/video-to-video.md) | create | Creates a video generation task from a video in Runway. |
| [Voice Dubbing](actions/voice-dubbing.md) | create | Creates a voice dubbing task in Runway. |
| [Voice Isolation](actions/voice-isolation.md) | create | Creates a voice isolation task in Runway. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Creates an ephemeral file upload in Runway. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Voice](actions/delete-voice.md) | delete | Deletes a voice from Runway. |
| [Get Voice](actions/get-voice.md) | read | Retrieves a voice from Runway. |
| [List Voices](actions/list-voices.md) | read | Retrieves voices from Runway. |

### Voicepreview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Voice](actions/preview-voice.md) | create | Creates a voice preview in Runway. |

