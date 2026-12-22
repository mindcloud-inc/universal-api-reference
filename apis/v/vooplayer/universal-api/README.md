# <img src="https://images.mindcloud.co/apps/icons/vooplayer_1775595851022.png" alt="Vooplayer logo" width="28" height="28"> Vooplayer: Universal API

Create, manage, and analyze Spotlightr/vooPlayer videos, projects, player settings, domains, students, and assets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vooplayer/latest
- **Category:** Content & Files / Storage
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://spotlightr.com
- **Vendor API docs:** https://app.spotlightr.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Vooplayer. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Vooplayer account. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Global Search](actions/global-search.md) | read | Finds matching records across your Vooplayer account. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video](actions/create-video.md) | create | Creates a new video in Vooplayer. |
| [Delete Videos](actions/delete-videos.md) | delete | Deletes one or more videos from Vooplayer. |
| [Get Video Metrics](actions/get-video-metrics.md) | read | Retrieves video analytics data from Vooplayer. |
| [List Videos](actions/list-videos.md) | read | Retrieves videos from Vooplayer by video or project. |
| [Set Video Source](actions/set-video-source.md) | update | Updates a video's source URL in Vooplayer. |
| [Update Video Player Settings](actions/update-video-player-settings.md) | update | Updates video player settings in Vooplayer. |

### Video View

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Views](actions/get-video-views.md) | read | Retrieves video view records from Vooplayer. |

### Whitelisted Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Whitelisted Domain](actions/add-whitelisted-domain.md) | create | Creates a whitelisted domain in Vooplayer. |
| [List Whitelisted Domains](actions/list-whitelisted-domains.md) | read | Retrieves whitelisted domains from your Vooplayer account. |

