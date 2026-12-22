# <img src="https://images.mindcloud.co/apps/icons/images-21_1774871510755.png" alt="Colossyan logo" width="28" height="28"> Colossyan: Universal API

Create and manage Colossyan video-generation jobs, generated videos, avatars, voices, and draft generation from knowledge inputs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/colossyan/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.colossyan.com
- **Vendor API docs:** https://docs.colossyan.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Voices](actions/list-voices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/colossyan/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Avatar](actions/create-avatar.md) | create | Creates a new avatar in Colossyan. |
| [List Avatars](actions/list-avatars.md) | read | Retrieves available avatars from Colossyan. |

### Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Draft From Knowledge](actions/generate-draft-from-knowledge.md) | create | Creates a draft from structured knowledge in Colossyan. |

### Generated Video

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Generated Video](actions/delete-generated-video.md) | delete | Deletes a generated video from Colossyan. |
| [Retrieve Generated Video](actions/retrieve-generated-video.md) | read | Retrieves a generated video from Colossyan. |

### Template Video Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video From Template](actions/create-video-from-template.md) | create | Creates a video generation job from a Colossyan template. |

### Video Generation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video Generation Job](actions/create-video-generation-job.md) | create | Creates a new video generation job in Colossyan. |
| [Delete Video Generation Job](actions/delete-video-generation-job.md) | delete | Deletes a video generation job from Colossyan. |
| [Retrieve Video Generation Job](actions/retrieve-video-generation-job.md) | read | Retrieves a video generation job from Colossyan. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List Voices](actions/list-voices.md) | read | Retrieves available voices from Colossyan. |

