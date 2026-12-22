# <img src="https://images.mindcloud.co/apps/icons/eyeson_1776908646702.png" alt="Eyeson logo" width="28" height="28"> Eyeson: Universal API

Eyeson is a video meeting API for creating and managing rooms, users, media layers, layouts, recordings, snapshots, broadcasts, and related real-time meeting resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eyeson/latest
- **Category:** Communication / Video Communications
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eyeson.com/
- **Vendor API docs:** https://docs.eyeson.com/docs/rest/eyeson-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Meeting Details](actions/get-meeting-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eyeson/actions/get-meeting-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [List Current Meetings](actions/list-current-meetings.md) | read |  |

### Meetings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Permalink](actions/create-permalink.md) | create |  |
| [Delete Permalink](actions/delete-permalink.md) | delete |  |
| [End Meeting](actions/end-meeting.md) | delete |  |
| [Force Stop Meeting](actions/force-stop-meeting.md) | delete |  |
| [Get Meeting Details](actions/get-meeting-details.md) | read |  |
| [Get Permalink](actions/get-permalink.md) | read |  |
| [List Permalinks](actions/list-permalinks.md) | read |  |
| [Lock Meeting](actions/lock-meeting.md) | update |  |
| [Set Meeting Layout](actions/set-meeting-layout.md) | update |  |
| [Start Meeting](actions/start-meeting.md) | create |  |
| [Start Permalink Meeting](actions/start-permalink-meeting.md) | create |  |
| [Update Permalink](actions/update-permalink.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Meeting Message](actions/send-meeting-message.md) | create |  |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recording](actions/get-recording.md) | read |  |
| [Start Recording](actions/start-recording.md) | create |  |
| [Stop Recording](actions/stop-recording.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Meeting Layer](actions/add-meeting-layer.md) | create |  |
| [Delete Meeting Layer](actions/delete-meeting-layer.md) | delete |  |
| [Start Broadcast](actions/start-broadcast.md) | create |  |
| [Start Meeting Playback](actions/start-meeting-playback.md) | create |  |
| [Stop Broadcast](actions/stop-broadcast.md) | delete |  |
| [Stop Meeting Playback](actions/stop-meeting-playback.md) | delete |  |
| [Update Broadcast Player URL](actions/update-broadcast-player-url.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting User](actions/get-meeting-user.md) | read |  |
| [List Meeting Users](actions/list-meeting-users.md) | read |  |
| [Register Guest User](actions/register-guest-user.md) | create |  |
| [Register Permalink Host User](actions/register-permalink-host-user.md) | create |  |
| [Remove Meeting User](actions/remove-meeting-user.md) | delete |  |
| [Remove Permalink Host User](actions/remove-permalink-host-user.md) | delete |  |

