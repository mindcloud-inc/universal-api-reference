# <img src="https://images.mindcloud.co/apps/icons/discord_1772571161467.png" alt="Discord logo" width="28" height="28"> Discord: Universal API

Chat, call, stream, and build communities across Discord servers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/discord/latest
- **Category:** Communication / Team Messaging
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://discord.com/
- **Vendor API docs:** https://docs.discord.com/developers/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discord/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a Discord channel by ID. |
| [List Guild Channels](actions/list-guild-channels.md) | read | Lists channels in a Discord guild. |
| [Trigger Typing Indicator](actions/trigger-typing-indicator.md) | create | Triggers a typing indicator in a Discord channel. |

### Guild

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Guilds](actions/list-current-user-guilds.md) | read | Lists the current user's guilds in Discord. |

### Guild Ban

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guild Ban](actions/create-guild-ban.md) | create | Creates a guild ban in Discord. |
| [Remove Guild Ban](actions/remove-guild-ban.md) | delete | Removes a guild ban in Discord. |

### Guild Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guild Member](actions/get-guild-member.md) | read | Retrieves a Discord guild member by user ID. |
| [List Guild Members](actions/list-guild-members.md) | read | Lists members in a Discord guild. |
| [Remove Guild Member](actions/remove-guild-member.md) | delete | Removes a member from a Discord guild. |
| [Update Guild Member](actions/update-guild-member.md) | update | Updates a member in a Discord guild. |

### Guild Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guild Role](actions/create-guild-role.md) | create | Creates a new role in a Discord guild. |
| [Delete Guild Role](actions/delete-guild-role.md) | delete | Deletes a role from a Discord guild. |
| [List Guild Roles](actions/list-guild-roles.md) | read | Lists roles in a Discord guild. |
| [Update Guild Role](actions/update-guild-role.md) | update | Updates a role in a Discord guild. |

### Interaction Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Interaction Response](actions/create-interaction-response.md) | create | Creates an interaction response in Discord. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a message in a Discord channel. |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from a Discord channel. |
| [List Messages](actions/list-messages.md) | read | Lists messages in a Discord channel. |
| [Update Message](actions/update-message.md) | update | Updates a message in a Discord channel. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Messages](actions/bulk-delete-messages.md) | delete | Deletes multiple messages from a Discord channel. |
| [Create Reaction](actions/create-reaction.md) | create | Creates a reaction on a Discord message. |
| [Delete Own Reaction](actions/delete-own-reaction.md) | delete | Deletes the current user's reaction from a Discord message. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current authenticated Discord user. |

