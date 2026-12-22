# <img src="https://images.mindcloud.co/apps/icons/id-qv4g3gyt-1773165879166_1773165889131.png" alt="Twitch logo" width="28" height="28"> Twitch: Universal API

Manage channels, schedules, polls, clips, and stream settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/twitch/latest
- **Category:** Marketing / Social Media
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.twitch.tv
- **Vendor API docs:** https://dev.twitch.tv/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Channel Stream Schedule](actions/get-channel-stream-schedule.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/get-channel-stream-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcasterId": "string"
  }
}'
```

## Actions (33)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Games](actions/list-games.md) | read | Retrieves game category records from Twitch. |
| [List Top Games](actions/list-top-games.md) | read | Retrieves top game categories from Twitch. |
| [Search Categories](actions/search-categories.md) | read | Searches Twitch categories using a query. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Followed Channels](actions/list-followed-channels.md) | read | Retrieves followed channels for a user from Twitch. |
| [Modify Channel Information](actions/modify-channel-information.md) | update | Updates broadcaster channel information in Twitch. |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat Settings](actions/get-chat-settings.md) | read | Retrieves channel chat settings from Twitch. |
| [Get Stream Key](actions/get-stream-key.md) | read | Retrieves a stream key from Twitch. |
| [List Channel Emotes](actions/list-channel-emotes.md) | read | Retrieves channel emote records from Twitch. |
| [List Channel Information](actions/list-channel-information.md) | read | Retrieves broadcaster channel information from Twitch. |
| [Search Channels](actions/search-channels.md) | read | Searches Twitch channels using a query. |
| [Update Chat Settings](actions/update-chat-settings.md) | update | Updates channel chat settings in Twitch. |

### Chatter

| Action | Operation | Description |
| --- | --- | --- |
| [List Chatters](actions/list-chatters.md) | read | Retrieves channel chatter records from Twitch. |

### Clip

| Action | Operation | Description |
| --- | --- | --- |
| [Create Clip](actions/create-clip.md) | create | Creates a new clip in Twitch. |

### Engagements

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Rewards](actions/create-custom-rewards.md) | create | Creates a custom reward in Twitch. |
| [Create Prediction](actions/create-prediction.md) | create | Creates a new prediction in Twitch. |
| [Delete Custom Reward](actions/delete-custom-reward.md) | delete | Deletes a custom reward from Twitch. |
| [End Prediction](actions/end-prediction.md) | update | Ends an existing prediction in Twitch. |
| [List Custom Rewards](actions/list-custom-rewards.md) | read | Retrieves custom reward records from Twitch. |

### Poll

| Action | Operation | Description |
| --- | --- | --- |
| [Create Poll](actions/create-poll.md) | create | Creates a new poll in Twitch. |
| [End Poll](actions/end-poll.md) | update | Ends an existing poll in Twitch. |
| [List Polls](actions/list-polls.md) | read | Retrieves broadcaster poll records from Twitch. |

### Prediction

| Action | Operation | Description |
| --- | --- | --- |
| [List Predictions](actions/list-predictions.md) | read | Retrieves broadcaster prediction records from Twitch. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [List Clips](actions/list-clips.md) | read | Retrieves clip records and metadata from Twitch. |
| [List Videos](actions/list-videos.md) | read | Retrieves video records and metadata from Twitch. |

### Schedule Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel Stream Schedule Segment](actions/create-channel-stream-schedule-segment.md) | create | Creates a stream schedule segment in Twitch. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Stream Schedule](actions/get-channel-stream-schedule.md) | read | Retrieves channel stream schedules from Twitch. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Channel Stream Schedule Segment](actions/delete-channel-stream-schedule-segment.md) | delete | Deletes a stream schedule segment from Twitch. |
| [Update Channel Stream Schedule Segment](actions/update-channel-stream-schedule-segment.md) | update | Updates a stream schedule segment in Twitch. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [List Followed Streams](actions/list-followed-streams.md) | read | Retrieves followed live streams from Twitch. |
| [List Streams](actions/list-streams.md) | read | Retrieves live stream records from Twitch. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves user profiles and metadata from Twitch. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Editors](actions/list-channel-editors.md) | read | Retrieves channel editor records from Twitch. |
| [List Channel Followers](actions/list-channel-followers.md) | read | Retrieves channel follower records from Twitch. |

