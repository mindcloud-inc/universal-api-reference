# <img src="https://images.mindcloud.co/apps/icons/missive_1773678918738.png" alt="Missive logo" width="28" height="28"> Missive: Universal API

Manage shared inboxes, conversations, and team collaboration

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/missive/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://missiveapp.com
- **Vendor API docs:** https://missiveapp.com/docs/developers/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Conversation](actions/get-conversation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/get-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (24)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Comments](actions/list-conversation-comments.md) | read | Retrieves comments from a Missive conversation. |

### Contact Book

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Books](actions/list-contact-books.md) | read | Retrieves contact books from your Missive workspace. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from your Missive workspace. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from your Missive workspace. |
| [Merge Conversations](actions/merge-conversations.md) | update | Merges conversations in your Missive workspace. |

### Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft](actions/create-draft.md) | create | Creates a draft in your Missive workspace. |
| [Delete Draft](actions/delete-draft.md) | delete | Deletes a draft from your Missive workspace. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incoming Message](actions/create-incoming-message.md) | create | Creates an incoming message in your Missive workspace. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from your Missive workspace. |
| [List Conversation Messages](actions/list-conversation-messages.md) | read | Retrieves messages from a Missive conversation. |
| [Search Messages by Email Message ID](actions/search-messages-by-email-message-id.md) | read | Finds Missive messages by email message ID. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from your Missive workspace. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a post in your Missive workspace. |
| [Delete Post](actions/delete-post.md) | delete | Deletes a post from your Missive workspace. |
| [List Conversation Posts](actions/list-conversation-posts.md) | read | Retrieves posts from a Missive conversation. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response](actions/create-response.md) | create | Creates a response in your Missive workspace. |
| [Get Response](actions/get-response.md) | read | Retrieves a response from your Missive workspace. |
| [List Responses](actions/list-responses.md) | read | Retrieves responses from your Missive workspace. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in your Missive workspace. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from your Missive workspace. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your Missive workspace. |
| [Update Task](actions/update-task.md) | update | Updates a task in your Missive workspace. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from your Missive workspace. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from your Missive workspace. |

