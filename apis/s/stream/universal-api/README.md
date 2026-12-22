# <img src="https://images.mindcloud.co/apps/icons/stream_1774629496821.png" alt="Stream logo" width="28" height="28"> Stream: Universal API

Manage Stream chat users, channels, messages, and moderation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stream/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getstream.io/
- **Vendor API docs:** https://getstream.io/chat/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get App Settings](actions/get-app-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stream/actions/get-app-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Settings](actions/get-app-settings.md) | read | Retrieves app settings from Stream. |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Or Create Channel](actions/get-or-create-channel.md) | create | Finds a channel in Stream, or creates it if needed. |
| [Hide Channel](actions/hide-channel.md) | update | Hides a channel in Stream. |
| [Search Channels](actions/search-channels.md) | read | Finds channels in Stream by filter criteria. |
| [Show Channel](actions/show-channel.md) | update | Shows a hidden channel in Stream. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Stream. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Send User Event](actions/send-user-event.md) | create | Sends a custom event to a user in Stream. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Poll](actions/create-poll.md) | create | Creates a new poll in Stream. |
| [Search Polls](actions/search-polls.md) | read | Finds polls in Stream by filter criteria. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from Stream. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Stream. |
| [List Channel Messages](actions/list-channel-messages.md) | read | Retrieves messages from a specific channel in Stream. |
| [List Message Replies](actions/list-message-replies.md) | read | Retrieves replies from a message thread in Stream. |
| [Search Messages](actions/search-messages.md) | read | Finds messages in Stream by search criteria. |
| [Send Message](actions/send-message.md) | create | Creates a new message in Stream. |
| [Update Message](actions/update-message.md) | update | Updates an existing message in Stream. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Reaction](actions/delete-reaction.md) | delete | Deletes a reaction from a Stream message. |
| [Send Reaction](actions/send-reaction.md) | create | Creates a reaction for a Stream message. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Search Threads](actions/search-threads.md) | read | Finds threads in Stream by filter criteria. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Ban User](actions/ban-user.md) | update | Bans a user in Stream. |
| [Deactivate User](actions/deactivate-user.md) | update | Deactivates a user in Stream. |
| [Reactivate User](actions/reactivate-user.md) | update | Reactivates a user in Stream. |
| [Unban User](actions/unban-user.md) | update | Unbans a user in Stream. |
| [Upsert Users](actions/upsert-users.md) | update | Creates or updates users in Stream. |

