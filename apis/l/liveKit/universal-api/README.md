# <img src="https://images.mindcloud.co/apps/icons/livekit-color_1776188816692.png" alt="LiveKit logo" width="28" height="28"> LiveKit: Universal API

LiveKit is an open source platform for realtime audio, video, telephony, and AI agent communications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/liveKit/latest
- **Category:** Communication / Video Communications
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://livekit.io
- **Vendor API docs:** https://docs.livekit.io/reference/server/server-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Rooms](actions/list-rooms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveKit/actions/list-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [List Participants](actions/list-participants.md) | read | Retrieves participants in a LiveKit room. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ingress](actions/create-ingress.md) | create | Creates a new ingress in LiveKit. |
| [Delete Ingress](actions/delete-ingress.md) | delete | Deletes an existing ingress from LiveKit. |
| [List Ingresses](actions/list-ingresses.md) | read | Retrieves ingresses from LiveKit. |
| [Update Ingress](actions/update-ingress.md) | update | Updates an existing ingress in LiveKit. |

### Meetings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room](actions/create-room.md) | create | Creates a new room in LiveKit. |
| [Delete Room](actions/delete-room.md) | delete | Deletes an existing room from LiveKit. |
| [List Rooms](actions/list-rooms.md) | read | Retrieves rooms from LiveKit. |
| [Update Room Metadata](actions/update-room-metadata.md) | update | Updates metadata for an existing LiveKit room. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Data](actions/send-data.md) | create | Sends data to participants in a LiveKit room. |

