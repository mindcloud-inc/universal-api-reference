# <img src="https://images.mindcloud.co/apps/icons/zoho-cliq_1773408506928.png" alt="Zoho Cliq logo" width="28" height="28"> Zoho Cliq: Universal API

Chat in channels, collaborate in threads, manage reminders, and track status updates in Zoho Cliq.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoCliq/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cliq.zoho.com/
- **Vendor API docs:** https://www.zoho.com/cliq/help/restapi/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Current Status](actions/retrieve-current-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/retrieve-current-status/run" \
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
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Zoho Cliq. |
| [Join Channel](actions/join-channel.md) | update | Joins a channel in Zoho Cliq. |
| [Leave Channel](actions/leave-channel.md) | update | Leaves a channel in Zoho Cliq. |
| [List Channels](actions/list-channels.md) | read | Retrieves Zoho Cliq channels by filters. |
| [Retrieve Channel](actions/retrieve-channel.md) | read | Retrieves a channel from Zoho Cliq by ID. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Zoho Cliq. |

### Channel Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Channel Members](actions/add-channel-members.md) | update | Adds members to a Zoho Cliq channel. |
| [List Channel Members](actions/list-channel-members.md) | read | Retrieves members of a Zoho Cliq channel. |
| [Remove Channel Members](actions/remove-channel-members.md) | delete | Removes members from a Zoho Cliq channel. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [List Direct Chats](actions/list-direct-chats.md) | read | Retrieves direct chats from Zoho Cliq. |

### Chat Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Chat Members](actions/list-chat-members.md) | read | Retrieves members of a Zoho Cliq chat. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Chat Message](actions/delete-chat-message.md) | delete | Deletes an existing chat message from Zoho Cliq. |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves messages from a Zoho Cliq chat. |
| [Retrieve Chat Message](actions/retrieve-chat-message.md) | read | Retrieves a chat message from Zoho Cliq by ID. |
| [Send Chat Message](actions/send-chat-message.md) | create | Creates a new chat message in Zoho Cliq. |
| [Update Chat Message](actions/update-chat-message.md) | update | Updates an existing chat message in Zoho Cliq. |

### Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Reminder](actions/complete-reminder.md) | update | Marks a Zoho Cliq reminder as complete. |
| [List Reminders](actions/list-reminders.md) | read | Retrieves all reminders from Zoho Cliq. |
| [Retrieve Reminder](actions/retrieve-reminder.md) | read | Retrieves a reminder from Zoho Cliq by ID. |
| [Set Self Reminder](actions/set-self-reminder.md) | create | Creates a self reminder in Zoho Cliq. |
| [Update Reminder](actions/update-reminder.md) | update | Updates an existing reminder in Zoho Cliq. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Current Status](actions/retrieve-current-status.md) | read | Retrieves the current user status from Zoho Cliq. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Get Thread Main Message](actions/get-thread-main-message.md) | read | Retrieves the main message of a Zoho Cliq thread. |
| [List Channel Threads](actions/list-channel-threads.md) | read | Retrieves threads from a Zoho Cliq channel. |

