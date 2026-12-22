# <img src="https://images.mindcloud.co/apps/icons/vimeo_1773247211690.png" alt="Vimeo logo" width="28" height="28"> Vimeo: Universal API

Manage Vimeo videos, uploads, folders, and playback

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vimeo/latest
- **Category:** Communication / Video Communications
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vimeo.com
- **Vendor API docs:** https://developer.vimeo.com/api/guides/start

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Channel](actions/get-channel.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/get-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1
  }
}'
```

## Actions (24)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel record from Vimeo. |
| [List Channels](actions/list-channels.md) | read | Retrieves channel records from the Vimeo API. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comment Replies](actions/list-comment-replies.md) | read | Retrieves replies to a Vimeo video comment. |
| [List Video Comments](actions/list-video-comments.md) | read | Retrieves comments on a Vimeo video. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project record from Vimeo. |
| [List Projects](actions/list-projects.md) | read | Retrieves a user's projects from Vimeo. |

### Showcase

| Action | Operation | Description |
| --- | --- | --- |
| [Add Video to Showcase](actions/add-video-to-showcase.md) | create | Adds a video to a showcase in Vimeo. |
| [Get Showcase](actions/get-showcase.md) | read | Retrieves a showcase record from Vimeo. |
| [List Available Video Showcases](actions/list-available-video-showcases.md) | read | Retrieves showcases available for a Vimeo video. |
| [List Showcases](actions/list-showcases.md) | read | Retrieves a user's showcases from Vimeo. |
| [Remove Video from Showcase](actions/remove-video-from-showcase.md) | delete | Deletes a video from a showcase in Vimeo. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Video Tags](actions/list-video-tags.md) | read | Retrieves tags for a Vimeo video. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user record from Vimeo. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Add Video to Project](actions/add-video-to-project.md) | create | Adds a video to a project in Vimeo. |
| [Delete Video](actions/delete-video.md) | delete | Deletes an existing video from Vimeo. |
| [Get Video](actions/get-video.md) | read | Retrieves a video record from Vimeo. |
| [List Channel Videos](actions/list-channel-videos.md) | read | Retrieves videos in a Vimeo channel. |
| [List Project Videos](actions/list-project-videos.md) | read | Retrieves videos in a Vimeo project. |
| [List Showcase Videos](actions/list-showcase-videos.md) | read | Retrieves videos in a Vimeo showcase. |
| [List User Videos](actions/list-user-videos.md) | read | Retrieves a user's uploaded videos from Vimeo. |
| [List Videos with Tag](actions/list-videos-with-tag.md) | read | Retrieves videos with a specific tag from Vimeo. |
| [Remove Video from Project](actions/remove-video-from-project.md) | delete | Deletes a video from a project in Vimeo. |
| [Search Videos](actions/search-videos.md) | read | Finds videos in Vimeo by search query. |
| [Update Video](actions/update-video.md) | update | Updates an existing video in Vimeo. |

