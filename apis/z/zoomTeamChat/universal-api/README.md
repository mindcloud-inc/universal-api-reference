# <img src="https://images.mindcloud.co/apps/icons/images-1_1773871978406.png" alt="Zoom Team Chat logo" width="28" height="28"> Zoom Team Chat: Universal API

Use Zoom Team Chat to list channels, contacts, sessions, messages, reminders, and shared spaces, and to send and manage Team Chat content through Zoom's API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zoomTeamChat/latest
- **Category:** Communication / Team Messaging
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zoom.us
- **Vendor API docs:** https://developers.zoom.us/docs/api/rest/reference/chat/methods/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List User's Channels](actions/list-user-channels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoomTeamChat/actions/list-user-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "me"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create |  |
| [Get Channel](actions/get-channel.md) | read |  |
| [List Account's Public Channels](actions/list-accounts-public-channels.md) | read |  |
| [List Shared Space Channels](actions/list-shared-space-channels.md) | read |  |
| [List User's Channels](actions/list-user-channels.md) | read |  |
| [Search User's Or Account's Channels](actions/search-users-or-accounts-channels.md) | read |  |
| [Update Channel](actions/update-channel.md) | update |  |

### Channel Activity Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Activity Logs](actions/list-channel-activity-logs.md) | read |  |

### Channel Administrator

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Administrators](actions/list-channel-administrators.md) | read |  |

### Channel Member

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Channel Members](actions/invite-channel-members.md) | create |  |
| [List Channel Members](actions/list-channel-members.md) | read |  |

### Channel Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Join Channel](actions/join-channel.md) | create |  |
| [Leave Channel](actions/leave-channel.md) | delete |  |

### Channel Retention Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Update Retention Policy Of A Channel](actions/update-retention-policy-of-a-channel.md) | update |  |

### Chat Session

| Action | Operation | Description |
| --- | --- | --- |
| [List User's Chat Sessions](actions/list-users-chat-sessions.md) | read |  |
| [Star Or Unstar Channel Or Contact User](actions/star-or-unstar-channel-or-contact-user.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get User's Contact Details](actions/get-users-contact-details.md) | read |  |
| [List User's Contacts](actions/list-users-contacts.md) | read |  |
| [Search Company Contacts](actions/search-company-contacts.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Send Chat File](actions/send-chat-file.md) | create |  |
| [Upload Chat File](actions/upload-chat-file.md) | create |  |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Send New Contact Invitation](actions/send-new-contact-invitation.md) | create |  |

### Mention Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel Mention Group](actions/create-channel-mention-group.md) | create |  |
| [List Channel Mention Groups](actions/list-channel-mention-groups.md) | read |  |
| [Update Channel Mention Group Information](actions/update-channel-mention-group-information.md) | update |  |

### Mention Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Channel Members To A Mention Group](actions/add-channel-members-to-a-mention-group.md) | update |  |
| [List Members Of A Mention Group](actions/list-members-of-a-mention-group.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete |  |
| [Get Message](actions/get-message.md) | read |  |
| [List User's Chat Messages](actions/list-users-chat-messages.md) | read |  |
| [Send Chat Message](actions/send-chat-message.md) | create |  |
| [Update Message](actions/update-message.md) | update |  |

### Message Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [React To Chat Message](actions/react-to-chat-message.md) | update |  |

### Message Status

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Message Read Or Unread](actions/mark-message-read-or-unread.md) | update |  |

### Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reminder Message](actions/create-reminder-message.md) | create |  |
| [List Reminders](actions/list-reminders.md) | read |  |

### Shared Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shared Space](actions/create-shared-space.md) | create |  |
| [Get Shared Space](actions/get-shared-space.md) | read |  |
| [List Shared Spaces](actions/list-shared-spaces.md) | read |  |

### Thread Message

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Thread](actions/retrieve-thread.md) | read |  |

