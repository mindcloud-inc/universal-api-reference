# <img src="https://images.mindcloud.co/apps/icons/vadootv_1776785901449.png" alt="Vadootv logo" width="28" height="28"> Vadootv: Universal API

Vadoo AI API for generating videos, captions, clips, podcasts, and AI character imagery from text or media inputs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vadootv/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vadoo.tv/
- **Vendor API docs:** https://docs.vadoo.tv/docs/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get my balance](actions/get-my-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-my-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Ai Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get all characters](actions/get-all-characters.md) | read | Retrieves AI characters from Vadootv. |

### Ai Clips Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI clips](actions/create-ai-clips.md) | create | Creates an AI clips job in Vadootv. |

### Ai Podcast

| Action | Operation | Description |
| --- | --- | --- |
| [Generate podcast](actions/generate-podcast.md) | create | Creates an AI podcast in Vadootv. |

### Ai Video

| Action | Operation | Description |
| --- | --- | --- |
| [Generate video](actions/generate-video.md) | create | Creates an AI video in Vadootv. |

### Background Music

| Action | Operation | Description |
| --- | --- | --- |
| [Get background music](actions/get-background-music.md) | read | Retrieves available background music tracks from Vadootv. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get my balance](actions/get-my-balance.md) | read | Retrieves your current credit balance from Vadootv. |

### Captioned Video

| Action | Operation | Description |
| --- | --- | --- |
| [Add captions](actions/add-captions.md) | create | Creates a captioned video in Vadootv. |

### Character Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get character image](actions/get-character-image.md) | read | Retrieves a generated character image URL from Vadootv. |

### Character Image Job

| Action | Operation | Description |
| --- | --- | --- |
| [Generate character image](actions/generate-character-image.md) | create | Creates a character image in Vadootv. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [Get languages](actions/get-languages.md) | read | Retrieves supported languages from Vadootv. |

### Style

| Action | Operation | Description |
| --- | --- | --- |
| [Get styles](actions/get-styles.md) | read | Retrieves available video styles from Vadootv. |

### Theme

| Action | Operation | Description |
| --- | --- | --- |
| [Get themes](actions/get-themes.md) | read | Retrieves available caption themes from Vadootv. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Get topics](actions/get-topics.md) | read | Retrieves available video topics from Vadootv. |

### Video Render

| Action | Operation | Description |
| --- | --- | --- |
| [Get video URL](actions/get-video-url.md) | read | Retrieves a generated video URL from Vadootv. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Get voices](actions/get-voices.md) | read | Retrieves available AI voices from Vadootv. |

