# <img src="https://images.mindcloud.co/apps/icons/bookoly_1776105324870.png" alt="Bookoly logo" width="28" height="28"> Bookoly: Universal API

Create videos, subtitles, speech, and transcripts with Bookoly

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bookoly/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bookoly.com
- **Vendor API docs:** https://bookoly.com/docs/api/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Token](actions/validate-api-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookoly/actions/validate-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Token](actions/validate-api-token.md) | read | Validates the current Bookoly API token. |

### Sound

| Action | Operation | Description |
| --- | --- | --- |
| [Combine Sounds](actions/combine-sounds.md) | create | Combines multiple sounds into one in Bookoly. |
| [Get Sound](actions/get-sound.md) | read | Retrieves a specific sound from Bookoly. |

### Speech

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speech Synthesis](actions/create-speech-synthesis.md) | create | Creates speech synthesis from text in Bookoly. |
| [Get Speech](actions/get-speech.md) | read | Retrieves a specific speech from Bookoly. |

### Speech Dialogue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speech Dialogue](actions/create-speech-dialogue.md) | create | Creates a speech dialogue in Bookoly. |
| [Get Speech Dialogue](actions/get-speech-dialogue.md) | read | Retrieves a specific speech dialogue from Bookoly. |

### Subtitle File

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Subtitle File](actions/generate-subtitle-file.md) | create | Creates a subtitle file in Bookoly. |
| [Get Subtitle File](actions/get-subtitle-file.md) | read | Retrieves a specific subtitle file from Bookoly. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcript](actions/create-transcript.md) | create | Creates a transcript from audio or video in Bookoly. |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves a specific transcript from Bookoly. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a specific user from Bookoly. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Add Audio To Video](actions/add-audio-to-video.md) | create | Adds audio to a video in Bookoly. |
| [Add Audio With Subtitle To Video](actions/add-audio-with-subtitle-to-video.md) | create | Adds audio with subtitles to a video in Bookoly. |
| [Add Subtitle To Video](actions/add-subtitle-to-video.md) | create | Adds subtitles to a video in Bookoly. |
| [Add Subtitle To Video From File](actions/add-subtitle-to-video-from-file.md) | create | Adds subtitles from a file to a video in Bookoly. |
| [Add Watermark To Video](actions/add-watermark-to-video.md) | create | Adds a watermark to a video in Bookoly. |
| [Blur Video](actions/blur-video.md) | create | Blurs a selected area of a video in Bookoly. |
| [Clip Video](actions/clip-video.md) | create | Clips a video to a selected segment in Bookoly. |
| [Create Video](actions/create-video.md) | create | Creates a new video in Bookoly. |
| [Create Video From Images/Videos](actions/create-video-from-images-videos.md) | create | Creates a video from images or videos in Bookoly. |
| [Crop Video](actions/crop-video.md) | create | Crops a video to a selected area in Bookoly. |
| [Extract Audio From Video](actions/extract-audio-from-video.md) | create | Extracts audio from a video in Bookoly. |
| [Frame Video](actions/frame-video.md) | create | Creates a video frame image in Bookoly. |
| [Get Video](actions/get-video.md) | read | Retrieves a specific video from Bookoly. |
| [Mute Video](actions/mute-video.md) | create | Removes audio from a video in Bookoly. |
| [Overlay Videos](actions/overlay-videos.md) | create | Creates an overlay video in Bookoly. |
| [Rotate Video](actions/rotate-video.md) | create | Rotates a video by fixed degrees in Bookoly. |
| [Scale Video](actions/scale-video.md) | create | Scales a video to new dimensions in Bookoly. |
| [Split Video Into Scenes](actions/split-video-into-scenes.md) | create | Splits a video into scenes in Bookoly. |
| [Stack Videos](actions/stack-videos.md) | create | Creates a stacked video in Bookoly. |

