# <img src="https://images.mindcloud.co/apps/icons/audius_1775682908049.png" alt="Audius logo" width="28" height="28"> Audius: Universal API

Stream tracks, manage playlists, and explore Audius artists and fans

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/audius/latest
- **Category:** Marketing / Social Media
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://audius.co/
- **Vendor API docs:** https://docs.audius.co/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Developer App](actions/get-developer-app.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/audius/actions/get-developer-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Track Comments](actions/get-track-comments.md) | read | Retrieves comments for an Audius track. |

### Developer App

| Action | Operation | Description |
| --- | --- | --- |
| [Get Developer App](actions/get-developer-app.md) | read | Retrieves a developer app from Audius by address. |
| [Register API Key](actions/register-api-key.md) | create | Creates API key credentials for an Audius developer app. |

### Playlist

| Action | Operation | Description |
| --- | --- | --- |
| [Get Playlist](actions/get-playlist.md) | read | Retrieves a playlist from Audius by ID. |

### Playlists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trending Playlists](actions/get-trending-playlists.md) | read | Retrieves trending playlists from Audius. |
| [Get User Playlists](actions/get-user-playlists.md) | read | Retrieves playlists created by an Audius user. |
| [Search Playlists](actions/search-playlists.md) | read | Finds playlists in Audius by query. |

### Track

| Action | Operation | Description |
| --- | --- | --- |
| [Get Track](actions/get-track.md) | read | Retrieves a track from Audius by ID. |

### Tracks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Tracks](actions/get-latest-tracks.md) | read | Retrieves latest tracks from Audius. |
| [Get Playlist Tracks](actions/get-playlist-tracks.md) | read | Retrieves tracks in an Audius playlist. |
| [Get Track Remixes](actions/get-track-remixes.md) | read | Retrieves remixes of an Audius track. |
| [Get Trending Tracks](actions/get-trending-tracks.md) | read | Retrieves trending tracks from Audius. |
| [Get User Tracks](actions/get-user-tracks.md) | read | Retrieves tracks created by an Audius user. |
| [Search Tracks](actions/search-tracks.md) | read | Finds tracks in Audius by query. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Audius by ID. |
| [Get User by Handle](actions/get-user-by-handle.md) | read | Retrieves a user from Audius by handle. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Users](actions/get-top-users.md) | read | Retrieves top users from Audius. |
| [Get User Followers](actions/get-user-followers.md) | read | Retrieves followers of an Audius user. |
| [Get User Following](actions/get-user-following.md) | read | Retrieves users followed by an Audius user. |
| [Search Users](actions/search-users.md) | read | Finds users in Audius by query. |

