# <img src="https://images.mindcloud.co/apps/icons/eranol_1775054999192.png" alt="Eranol logo" width="28" height="28"> Eranol: Universal API

Create, edit, and convert videos and audio with Eranol

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eranol/latest
- **Category:** Communication / Video Communications
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eranol.com/
- **Vendor API docs:** https://www.eranol.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eranol/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Account Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Key](actions/verify-api-key.md) | read | Verifies whether your Eranol API key is valid. |

### Media Job

| Action | Operation | Description |
| --- | --- | --- |
| [Add Background Audio](actions/add-background-audio.md) | create | Creates a background audio job in Eranol. |
| [Add Intro](actions/add-intro.md) | create | Creates an intro addition job in Eranol. |
| [Add Outro](actions/add-outro.md) | create | Creates an outro addition job in Eranol. |
| [Convert Audio To MP3](actions/convert-audio-to-mp3.md) | create | Creates an MP3 conversion job in Eranol. |
| [Convert Audio To WAV](actions/convert-audio-to-wav.md) | create | Creates a WAV conversion job in Eranol. |
| [Convert Image To JPG](actions/convert-image-to-jpg.md) | create | Creates a JPG conversion job in Eranol. |
| [Convert Image To WebP](actions/convert-image-to-webp.md) | create | Creates a WebP conversion job in Eranol. |
| [Convert Video To MP4](actions/convert-video-to-mp4.md) | create | Creates an MP4 conversion job in Eranol. |
| [Convert Video To WebM](actions/convert-video-to-webm.md) | create | Creates a WebM conversion job in Eranol. |
| [Delete Job](actions/delete-job.md) | delete | Deletes an existing processing job from Eranol. |
| [Extract Audio From Video](actions/extract-audio-from-video.md) | create | Creates an audio extraction job in Eranol. |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves the status of an Eranol job. |

### Media Job Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Result](actions/get-job-result.md) | read | Retrieves the result of an Eranol job. |

