# <img src="https://images.mindcloud.co/apps/icons/invidious_1776179192415.png" alt="Invidious logo" width="28" height="28"> Invidious: Universal API

Use Invidious to search, inspect, and manage YouTube-style video data through a selected Invidious instance.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/invidious/latest
- **Category:** Marketing / Social Media
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://invidious.io/
- **Vendor API docs:** https://docs.invidious.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Stats](actions/get-stats.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invidious/actions/get-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Caption

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Captions](actions/get-video-captions.md) | read |  |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read |  |
| [Get Channel Related Channels](actions/get-channel-related-channels.md) | read |  |

### Clip

| Action | Operation | Description |
| --- | --- | --- |
| [Get Clip](actions/get-clip.md) | read |  |

### Comment Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Get Community Post Comments](actions/get-community-post-comments.md) | read |  |
| [Get Video Comments](actions/get-video-comments.md) | read |  |

### Community Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Community](actions/get-channel-community.md) | read |  |
| [Get Community Post](actions/get-community-post.md) | read |  |

### Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Feed](actions/get-auth-feed.md) | read |  |

### Hashtag Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hashtag Results](actions/get-hashtag-results.md) | read |  |

### Instance Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stats](actions/get-stats.md) | read |  |

### Mix

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mix](actions/get-mix.md) | read |  |

### Playlist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Auth Playlist](actions/create-auth-playlist.md) | create |  |
| [Delete Auth Playlist](actions/delete-auth-playlist.md) | delete |  |
| [Get Auth Playlist](actions/get-auth-playlist.md) | read |  |
| [Get Channel Playlists](actions/get-channel-playlists.md) | read |  |
| [Get Playlist](actions/get-playlist.md) | read |  |
| [List Auth Playlists](actions/list-auth-playlists.md) | read |  |
| [Update Auth Playlist](actions/update-auth-playlist.md) | update |  |

### Playlist Video

| Action | Operation | Description |
| --- | --- | --- |
| [Add Video To Auth Playlist](actions/add-video-to-auth-playlist.md) | create |  |
| [Remove Video From Auth Playlist](actions/remove-video-from-auth-playlist.md) | delete |  |

### Podcast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Podcasts](actions/get-channel-podcasts.md) | read |  |

### Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Preferences](actions/get-auth-preferences.md) | read |  |
| [Update Auth Preferences](actions/update-auth-preferences.md) | update |  |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Releases](actions/get-channel-releases.md) | read |  |

### Resolved Url

| Action | Operation | Description |
| --- | --- | --- |
| [Resolve URL](actions/resolve-url.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Channel](actions/search-channel.md) | read |  |
| [Search Videos And Channels](actions/search-videos-and-channels.md) | read |  |

### Search Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Suggestions](actions/get-search-suggestions.md) | read |  |

### Short Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Shorts](actions/get-channel-shorts.md) | read |  |

### Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Streams](actions/get-channel-streams.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Add Auth Subscription](actions/add-auth-subscription.md) | create |  |
| [List Auth Subscriptions](actions/list-auth-subscriptions.md) | read |  |
| [Remove Auth Subscription](actions/remove-auth-subscription.md) | delete |  |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Latest Videos](actions/get-channel-latest-videos.md) | read |  |
| [Get Channel Videos](actions/get-channel-videos.md) | read |  |
| [Get Popular Videos](actions/get-popular-videos.md) | read |  |
| [Get Trending Videos](actions/get-trending-videos.md) | read |  |
| [Get Video](actions/get-video.md) | read |  |

### Video Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Annotations](actions/get-video-annotations.md) | read |  |

