# <img src="https://images.mindcloud.co/apps/icons/element_1776361246544.png" alt="Element logo" width="28" height="28"> Element: Universal API

Element is a Matrix client for secure team communication and collaboration. This draft wraps the Matrix Client-Server API for authenticated account and messaging operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/element/latest
- **Category:** Communication / Team Messaging
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://element.io/
- **Vendor API docs:** https://docs.element.io/latest/element-support/advanced-administration/getting-started-using-the-client-server-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/element/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capabilities](actions/get-capabilities.md) | read | Retrieves supported capabilities from Element. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room](actions/create-room.md) | create | Creates a room in Element. |
| [Forget Room](actions/forget-room.md) | delete | Forgets a room in Element for the current user. |
| [Get Joined Rooms](actions/get-joined-rooms.md) | read | Retrieves joined rooms from Element. |
| [Get Room State](actions/get-room-state.md) | read | Retrieves a room's state from Element. |
| [Join Room](actions/join-room.md) | create | Joins a room in Element by ID or alias. |
| [Leave Room](actions/leave-room.md) | update | Leaves a room in Element for the current user. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device](actions/get-device.md) | read | Retrieves a device from Element. |
| [Get Devices](actions/get-devices.md) | read | Retrieves devices from Element. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Room Event](actions/get-room-event.md) | read | Retrieves a room event from Element. |
| [Send Room Message](actions/send-room-message.md) | create | Creates a message in an Element room. |
| [Set Typing Indicator](actions/set-typing-indicator.md) | update | Updates a room's typing indicator in Element. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pushers](actions/get-pushers.md) | read | Retrieves push notification pushers from Element. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Element. |
| [Get Joined Members](actions/get-joined-members.md) | read | Retrieves joined room members from Element. |
| [Get Presence Status](actions/get-presence-status.md) | read | Retrieves a user's presence status from Element. |
| [Get Profile](actions/get-profile.md) | read | Retrieves a user's profile from Element. |
| [Search User Directory](actions/search-user-directory.md) | read | Finds users in Element by search term. |
| [Set Display Name](actions/set-display-name.md) | update | Updates a user's display name in Element. |
| [Set Presence Status](actions/set-presence-status.md) | update | Updates a user's presence status in Element. |

