# <img src="https://images.mindcloud.co/apps/icons/twist_1773852264951.png" alt="Twist logo" width="28" height="28"> Twist: Universal API

Manage Twist workspaces, channels, threads, and async messages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/twist/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://twist.com/
- **Vendor API docs:** https://developer.twist.com/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Attachment](actions/upload-attachment.md) | create | Uploads a new attachment to Twist. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Channel](actions/archive-channel.md) | update | Archives an existing channel in Twist. |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Twist. |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Twist by ID. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from a Twist workspace. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Twist. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in a Twist thread. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from a Twist thread. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get or Create Conversation](actions/get-or-create-conversation.md) | create | Finds a Twist conversation, or creates one if needed. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from a Twist workspace. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message in a Twist conversation. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from a Twist conversation. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Content](actions/search-content.md) | read | Finds threads and messages in Twist by query. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thread](actions/create-thread.md) | create | Creates a new thread in a Twist channel. |
| [Get Thread](actions/get-thread.md) | read | Retrieves a thread from Twist by ID. |
| [List Threads](actions/list-threads.md) | read | Retrieves threads from a Twist channel or workspace. |
| [List Unread Threads](actions/list-unread-threads.md) | read | Retrieves unread threads from a Twist workspace. |
| [Mark Thread as Read](actions/mark-thread-as-read.md) | update | Marks a Twist thread as read. |
| [Move Thread to Channel](actions/move-thread-to-channel.md) | update | Moves a thread to another Twist channel. |
| [Update Thread](actions/update-thread.md) | update | Updates an existing thread in Twist. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current authenticated user from Twist. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Workspace](actions/get-default-workspace.md) | read | Retrieves the default workspace from Twist. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Twist by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves all accessible workspaces from Twist. |

