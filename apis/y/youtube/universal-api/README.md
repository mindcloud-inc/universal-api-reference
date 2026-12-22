# <img src="https://images.mindcloud.co/apps/icons/you-tube_1772219925923.png" alt="YouTube logo" width="28" height="28"> YouTube: Universal API

Manage channels, videos, playlists, captions, and thumbnails

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/youtube/latest
- **Category:** Marketing / Social Media
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.youtube.com
- **Vendor API docs:** https://developers.google.com/youtube/v3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Channels](actions/list-channels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youtube/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "part": "snippet,contentDetails,statistics"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves channel activity items from YouTube. |

### Caption

| Action | Operation | Description |
| --- | --- | --- |
| [List Captions](actions/list-captions.md) | read | Retrieves caption tracks for a YouTube video. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves one or more channels from YouTube. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in YouTube. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read | Retrieves comments or replies from YouTube. |

### Comment Thread

| Action | Operation | Description |
| --- | --- | --- |
| [List Comment Threads](actions/list-comment-threads.md) | read | Retrieves comment threads for YouTube videos or channels. |

### Playlist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Playlist](actions/create-playlist.md) | create | Creates a new playlist in YouTube. |
| [List Playlists](actions/list-playlists.md) | read | Retrieves one or more playlists from YouTube. |
| [Update Playlist](actions/update-playlist.md) | update | Updates an existing playlist in YouTube. |

### Playlist Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Playlist Items](actions/list-playlist-items.md) | read | Retrieves items from a YouTube playlist. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Videos](actions/search-videos.md) | read | Searches YouTube for videos by default. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves one or more subscriptions from YouTube. |

### Thumbnail

| Action | Operation | Description |
| --- | --- | --- |
| [Set Thumbnail](actions/set-thumbnail.md) | update | Sets a custom thumbnail for a YouTube video. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Video](actions/delete-video.md) | delete | Deletes an existing video from YouTube. |
| [Get Video Rating](actions/get-video-rating.md) | read | Retrieves the authenticated user's rating for YouTube videos. |
| [List Videos](actions/list-videos.md) | read | Retrieves one or more videos from YouTube. |
| [Rate Video](actions/rate-video.md) | update | Sets the authenticated user's rating for a YouTube video. |
| [Update Video](actions/update-video.md) | update | Updates an existing video in YouTube. |
| [Upload Video](actions/upload-video.md) | create | Uploads a new video to YouTube. |

### Video Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Video Categories](actions/list-video-categories.md) | read | Retrieves available video categories from YouTube. |

