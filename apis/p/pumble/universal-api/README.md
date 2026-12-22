# <img src="https://images.mindcloud.co/apps/icons/pumble_1773779953861.png" alt="Pumble logo" width="28" height="28"> Pumble: Universal API

Send messages, manage channels, and schedule posts in Pumble

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pumble/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pumble.com
- **Vendor API docs:** https://pumble-api-keys.addons.marketplace.cake.com/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Pumble. |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Pumble by ID or name. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from Pumble. |

### Channel Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add Users to Channel](actions/add-users-to-channel.md) | create | Adds users to a Pumble channel. |
| [Remove User from Channel](actions/remove-user-from-channel.md) | delete | Removes a user from a Pumble channel. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List User Groups](actions/list-user-groups.md) | read | Retrieves user groups from a Pumble workspace. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from Pumble. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Pumble by ID. |
| [List Channel Messages](actions/list-channel-messages.md) | read | Retrieves messages from a Pumble channel. |
| [List Thread Replies](actions/list-thread-replies.md) | read | Retrieves replies for a Pumble thread message. |
| [Reply to Message](actions/reply-to-message.md) | create | Creates a reply to a Pumble channel message. |
| [Search Messages](actions/search-messages.md) | read | Finds messages in Pumble by search criteria. |
| [Send Direct Message to Group](actions/send-direct-message-to-group.md) | create | Creates a direct message to a Pumble user group. |
| [Send Direct Message to User](actions/send-direct-message-to-user.md) | create | Creates a direct message to a Pumble user. |
| [Send Message to Channel](actions/send-message-to-channel.md) | create | Creates a new message in a Pumble channel. |
| [Update Message](actions/update-message.md) | update | Updates the text of a Pumble message. |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Add Reaction to Message](actions/add-reaction-to-message.md) | create | Adds a reaction to a Pumble message. |

### Scheduled Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scheduled Message](actions/create-scheduled-message.md) | create | Creates a scheduled message in Pumble. |
| [Delete Scheduled Message](actions/delete-scheduled-message.md) | delete | Deletes a scheduled message from Pumble. |
| [Get Scheduled Message](actions/get-scheduled-message.md) | read | Retrieves a scheduled message from Pumble by ID. |
| [List Scheduled Messages](actions/list-scheduled-messages.md) | read | Retrieves scheduled messages from Pumble. |
| [Update Scheduled Message](actions/update-scheduled-message.md) | update | Updates an existing scheduled message in Pumble. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves current user details from Pumble. |
| [List Users](actions/list-users.md) | read | Retrieves users from a Pumble workspace. |

