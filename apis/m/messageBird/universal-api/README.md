# <img src="https://images.mindcloud.co/apps/icons/message-bird_1774035424416.png" alt="MessageBird logo" width="28" height="28"> MessageBird: Universal API

Manage Bird conversations, channels, and customer messages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/messageBird/latest
- **Category:** Communication / Team Messaging
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bird.com
- **Vendor API docs:** https://docs.bird.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspace Channels](actions/list-workspace-channels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/list-workspace-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

## Actions (50)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read |  |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read |  |
| [Get Channel Details for a Contact](actions/get-channel-details-for-a-contact.md) | read |  |
| [Get Conversations Configuration](actions/get-conversations-configuration.md) | read |  |
| [List Workspace Channels](actions/list-workspace-channels.md) | read |  |
| [Update Conversations Configuration](actions/update-conversations-configuration.md) | update |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Delete Conversation](actions/delete-conversation.md) | delete |  |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |
| [List Participant Conversations](actions/list-participant-conversations.md) | read |  |
| [List Participant Conversations by Identifier](actions/list-participant-conversations-by-identifier.md) | read |  |
| [Update Conversation](actions/update-conversation.md) | update |  |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation Participant](actions/add-conversation-participant.md) | create |  |
| [Create Navigator](actions/create-navigator.md) | create |  |
| [Delete Conversation Participant](actions/delete-conversation-participant.md) | delete |  |
| [Delete Navigator](actions/delete-navigator.md) | delete |  |
| [Get Conversation Participant](actions/get-conversation-participant.md) | read |  |
| [Get Conversation Participant by Identifier](actions/get-conversation-participant-by-identifier.md) | read |  |
| [Get Navigator](actions/get-navigator.md) | read |  |
| [Get Navigator Coverage](actions/get-navigator-coverage.md) | read |  |
| [List Conversation Participants](actions/list-conversation-participants.md) | read |  |
| [List Navigators](actions/list-navigators.md) | read |  |
| [Update Conversation Participant](actions/update-conversation-participant.md) | update |  |
| [Update Conversation Participant by Identifier](actions/update-conversation-participant-by-identifier.md) | update |  |
| [Update Navigator](actions/update-navigator.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Message](actions/create-conversation-message.md) | create |  |
| [Create Pre-Signed Upload](actions/create-pre-signed-upload.md) | create |  |
| [Delete Conversation Message](actions/delete-conversation-message.md) | delete |  |
| [Get Channel Message](actions/get-channel-message.md) | read |  |
| [Get Conversation Message](actions/get-conversation-message.md) | read |  |
| [List Channel Messages](actions/list-channel-messages.md) | read |  |
| [List Conversation Messages](actions/list-conversation-messages.md) | read |  |
| [List Message Interactions](actions/list-message-interactions.md) | read |  |
| [List Workspace Messages](actions/list-workspace-messages.md) | read |  |
| [Send Navigator Message](actions/send-navigator-message.md) | create |  |
| [Update Conversation Message](actions/update-conversation-message.md) | update |  |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Add Allow/Block Rules in Bulk](actions/add-allowblock-rules-in-bulk.md) | create |  |
| [Create Allow/Block Rule](actions/create-allowblock-rule.md) | create |  |
| [Delete Allow/Block Rule](actions/delete-allowblock-rule.md) | delete |  |
| [Get Allow/Block Bulk Upload Status](actions/get-allowblock-bulk-upload-status.md) | read |  |
| [Get Allow/Block Rule](actions/get-allowblock-rule.md) | read |  |
| [List Allow/Block Rules](actions/list-allowblock-rules.md) | read |  |
| [Update Allow/Block Rule](actions/update-allowblock-rule.md) | update |  |
| [Update Antispam Setting](actions/update-antispam-setting.md) | update |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [Delete Workspace](actions/delete-workspace.md) | delete |  |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

