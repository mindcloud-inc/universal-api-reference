# <img src="https://images.mindcloud.co/apps/icons/font-original_1772833275283.png" alt="Front logo" width="28" height="28"> Front: Universal API

Manage shared inbox conversations, contacts, drafts, tags, and comments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/front/latest
- **Category:** Support / Ticketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://front.com
- **Vendor API docs:** https://dev.frontapp.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Token Details](actions/get-api-token-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/front/actions/get-api-token-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Assigned Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Assigned Conversations](actions/list-assigned-conversations.md) | read | Retrieves conversations assigned to a teammate in Front. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves a list of channels from Front. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create | Creates a conversation comment in Front. |
| [List Conversation Comments](actions/list-conversation-comments.md) | read | Retrieves a list of conversation comments from Front. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Token Details](actions/get-api-token-details.md) | read | Retrieves API token details from Front. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Front. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Front. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Front. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Conversations](actions/list-contact-conversations.md) | read | Retrieves a list of contact conversations from Front. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation Followers](actions/add-conversation-followers.md) | create | Adds followers to a conversation in Front. |
| [Add Conversation Tag](actions/add-conversation-tag.md) | create | Adds a tag to a conversation in Front. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves detailed conversation information from Front. |
| [List Conversation Followers](actions/list-conversation-followers.md) | read | Retrieves a list of conversation followers from Front. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves a list of conversations from Front. |
| [Remove Conversation Tag](actions/remove-conversation-tag.md) | delete | Removes a tag from a conversation in Front. |
| [Search Conversations](actions/search-conversations.md) | read | Finds conversations in Front by query. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in Front. |
| [Update Conversation Assignee](actions/update-conversation-assignee.md) | update | Updates a conversation assignee in Front. |

### Drafts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Reply](actions/create-draft-reply.md) | create | Creates a draft reply in Front. |
| [Delete Message Draft](actions/delete-message-draft.md) | delete | Deletes an existing message draft from Front. |
| [Edit Message Draft](actions/edit-message-draft.md) | update | Updates an existing message draft in Front. |
| [List Conversation Drafts](actions/list-conversation-drafts.md) | read | Retrieves a list of conversation drafts from Front. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read | Retrieves detailed message information from Front. |
| [List Conversation Messages](actions/list-conversation-messages.md) | read | Retrieves a list of conversation messages from Front. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Notes](actions/list-contact-notes.md) | read | Retrieves a list of contact notes from Front. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves a list of tags from Front. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves a list of teams from Front. |

### Teammate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Teammate](actions/get-teammate.md) | read | Retrieves detailed teammate information from Front. |
| [List Teammates](actions/list-teammates.md) | read | Retrieves a list of teammates from Front. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read | Retrieves a list of views from Front. |

