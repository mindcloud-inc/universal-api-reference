# <img src="https://images.mindcloud.co/apps/icons/minimax-color_1776093491954.png" alt="Minimax logo" width="28" height="28"> Minimax: Universal API

Generate and manage MiniMax text, speech, image, video, music, voice, and file workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/minimax/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://platform.minimax.io
- **Vendor API docs:** https://platform.minimax.io/docs/api-reference/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minimax/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purpose": "t2a_async_input"
  }
}'
```

## Actions (30)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Minimax. |
| [List Files](actions/list-files.md) | read | Retrieves files from Minimax. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves a file from Minimax. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Minimax. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Compatible Anthropic Messages](actions/compatible-anthropic-messages.md) | create |  |
| [Compatible OpenAI Chat Completions](actions/compatible-openai-chat-completions.md) | create |  |
| [Create First & Last Frame Video Generation Task](actions/create-first-and-last-frame-video-generation-task.md) | create | Creates a first-and-last-frame video task in Minimax. |
| [Create Speech Generation Task](actions/create-speech-generation-task.md) | create | Creates a speech generation task in Minimax. |
| [Create Text-to-Video Generation Task](actions/create-text-to-video-generation-task.md) | create | Creates a text-to-video generation task in Minimax. |
| [Create Video Agent Task](actions/create-video-agent-task.md) | create | Creates a video agent task in Minimax. |
| [Delete Voice](actions/delete-voice.md) | delete | Deletes a voice from Minimax. |
| [Get Voice](actions/get-voice.md) | read | Retrieves available voices from Minimax. |
| [Image-to-Image Generation](actions/image-to-image-generation.md) | create | Creates images from image input in Minimax. |
| [Image-to-Video Task](actions/image-to-video-task.md) | create | Creates an image-to-video task in Minimax. |
| [Lyrics Generation](actions/lyrics-generation.md) | create | Creates song lyrics in Minimax. |
| [Music Generation](actions/music-generation.md) | create | Creates music in Minimax. |
| [Query Speech Generation Task Status](actions/query-speech-generation-task-status.md) | read | Retrieves a speech generation task status from Minimax. |
| [Query Video Generation Task Status](actions/query-video-generation-task-status.md) | read | Retrieves a video generation task status from Minimax. |
| [Query Video Template Generation Task](actions/query-video-template-generation-task.md) | read | Retrieves a video agent task status from Minimax. |
| [Retrieve Content](actions/retrieve-content.md) | read | Retrieves file content from Minimax. |
| [Subject-Reference to Video Generation Task](actions/subject-reference-to-video-generation-task.md) | create | Creates a subject-reference video task in Minimax. |
| [Text Chat](actions/text-chat.md) | create | Creates a chat completion in Minimax. |
| [Text Generation](actions/text-generation.md) | create | Creates text output in Minimax. |
| [Text to Image Generation](actions/text-to-image-generation.md) | create | Creates images from text in Minimax. |
| [Text to Speech (T2A) HTTP](actions/text-to-speech-t2a-http.md) | create | Creates speech from text in Minimax. |
| [Upload Audio for Voice Cloning](actions/upload-audio-for-voice-cloning.md) | create | Uploads voice-cloning audio to Minimax. |
| [Upload Prompt Audio](actions/upload-prompt-audio.md) | create | Uploads prompt audio to Minimax. |
| [Video Download](actions/video-download.md) | create | Retrieves a generated video file from Minimax. |
| [Voice Clone](actions/voice-clone.md) | create | Creates a cloned voice in Minimax. |
| [Voice Design](actions/voice-design.md) | create | Creates a designed voice in Minimax. |

