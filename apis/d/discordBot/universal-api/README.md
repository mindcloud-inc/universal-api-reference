# <img src="https://images.mindcloud.co/apps/icons/toppng_1778014226245.png" alt="Discord-Bot logo" width="28" height="28"> Discord-Bot: Universal API

Operate Discord as a bot through the Discord REST API for server, channel, message, member, role, invite, webhook, and thread workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/discordBot/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://discord.com
- **Vendor API docs:** https://docs.discord.com/developers/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Bot User](actions/get-current-bot-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-current-bot-user/run" \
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
| [Create Guild Channel](actions/create-guild-channel.md) | create | Creates a channel in a Discord guild. |
| [Delete Channel](actions/delete-channel.md) | delete | Deletes or closes a Discord channel. |
| [Get Channel](actions/get-channel.md) | read | Retrieves a Discord channel by ID. |
| [List Guild Channels](actions/list-guild-channels.md) | read | Retrieves channels for a Discord guild. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Discord. |

### Guild

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guild](actions/get-guild.md) | read | Retrieves a Discord guild by ID. |

### Guild Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guild Member](actions/get-guild-member.md) | read | Retrieves a member from a Discord guild. |
| [List Guild Members](actions/list-guild-members.md) | read | Retrieves members from a Discord guild. |
| [Search Guild Members](actions/search-guild-members.md) | read | Finds Discord guild members by username or nickname prefix. |

### Guild Member Role

| Action | Operation | Description |
| --- | --- | --- |
| [Add Guild Member Role](actions/add-guild-member-role.md) | create | Adds a role to a Discord guild member. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Messages](actions/bulk-delete-messages.md) | delete | Deletes multiple messages from a Discord channel. |
| [Create Message](actions/create-message.md) | create | Creates a message in a Discord channel. |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from a Discord channel. |
| [Edit Message](actions/edit-message.md) | update | Updates an existing message in Discord. |
| [Get Channel Message](actions/get-channel-message.md) | read | Retrieves a specific message from Discord. |
| [List Channel Messages](actions/list-channel-messages.md) | read | Retrieves messages from a Discord channel. |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reaction](actions/create-reaction.md) | create | Creates a reaction on a Discord message. |
| [Delete Own Reaction](actions/delete-own-reaction.md) | delete | Deletes the bot's reaction from a Discord message. |
| [Get Reactions](actions/get-reactions.md) | read | Retrieves users who reacted to a Discord message. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guild Role](actions/create-guild-role.md) | create | Creates a role in a Discord guild. |
| [Delete Guild Role](actions/delete-guild-role.md) | delete | Deletes a role from a Discord guild. |
| [List Guild Roles](actions/list-guild-roles.md) | read | Retrieves roles from a Discord guild. |

### Typing Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Typing Indicator](actions/trigger-typing-indicator.md) | create | Triggers a typing indicator in a Discord channel. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Bot User](actions/get-current-bot-user.md) | read | Retrieves the current bot user from Discord. |

