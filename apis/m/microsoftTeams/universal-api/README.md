# <img src="https://images.mindcloud.co/apps/icons/microsoft-office-teams-logo-512px_1776190929973.png" alt="Microsoft Teams logo" width="28" height="28"> Microsoft Teams: Universal API

Access Microsoft Teams collaboration data and actions through Microsoft Graph, including teams, channels, chats, messages, tabs, files folders, and installed apps. This app uses delegated Microsoft Entra OAuth2 for work or school accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftTeams/latest
- **Category:** Communication / Team Messaging
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/microsoft-teams
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/api/resources/teams-api-overview?view=graph-rest-1.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Joined Teams](actions/list-joined-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-joined-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Tabs](actions/list-channel-tabs.md) | read | Retrieves channel tabs from Microsoft Teams. |
| [List Chat Installed Apps](actions/list-chat-installed-apps.md) | read | Retrieves installed apps for a Microsoft Teams chat. |
| [List Team Installed Apps](actions/list-team-installed-apps.md) | read | Retrieves installed apps for a Microsoft Teams team. |

### Channel Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Channel File](actions/upload-channel-file.md) | create |  |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Microsoft Teams. |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Microsoft Teams. |
| [Get Team Primary Channel](actions/get-team-primary-channel.md) | read | Retrieves a team's primary channel from Microsoft Teams. |
| [List All Team Channels](actions/list-all-team-channels.md) | read | Retrieves all team channels from Microsoft Teams. |
| [List Team Channels](actions/list-team-channels.md) | read | Retrieves team channels from Microsoft Teams. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Microsoft Teams. |

### Chat Files

| Action | Operation | Description |
| --- | --- | --- |
| [Share File](actions/share-file.md) | update |  |
| [Upload Chat File](actions/upload-chat-file.md) | create |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/create-chat.md) | create | Creates a new chat in Microsoft Teams. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from Microsoft Teams. |
| [List Chats](actions/list-chats.md) | read | Retrieves chats from Microsoft Teams. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Files Folder](actions/get-channel-files-folder.md) | read | Retrieves a channel's files folder from Microsoft Teams. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Members](actions/list-channel-members.md) | read | Retrieves channel members from Microsoft Teams. |
| [List Chat Members](actions/list-chat-members.md) | read | Retrieves chat members from Microsoft Teams. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Microsoft Teams. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Message Replies](actions/list-channel-message-replies.md) | read | Retrieves replies to a Microsoft Teams channel message. |
| [List Channel Messages](actions/list-channel-messages.md) | read | Retrieves channel messages from Microsoft Teams. |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves chat messages from Microsoft Teams. |
| [Reply To Channel Message](actions/reply-to-channel-message.md) | create | Creates a reply to a Microsoft Teams channel message. |
| [Send Channel Message](actions/send-channel-message.md) | create | Creates a new channel message in Microsoft Teams. |
| [Send Chat Message](actions/send-chat-message.md) | create | Creates a new chat message in Microsoft Teams. |
| [Soft Delete Channel Message](actions/soft-delete-channel-message.md) | delete |  |
| [Soft Delete Channel Message Reply](actions/soft-delete-channel-message-reply.md) | delete |  |
| [Soft Delete Chat Message](actions/soft-delete-chat-message.md) | delete |  |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Microsoft Teams. |
| [List Joined Teams](actions/list-joined-teams.md) | read | Retrieves teams you've joined in Microsoft Teams. |

