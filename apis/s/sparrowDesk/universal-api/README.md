# <img src="https://images.mindcloud.co/apps/icons/icon0_1775064684873.png" alt="SparrowDesk logo" width="28" height="28"> SparrowDesk: Universal API

SparrowDesk helpdesk REST API for contacts, conversations, members, tags, and conversation-field management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sparrowDesk/latest
- **Category:** Support / Ticketing
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sparrowdesk.com
- **Vendor API docs:** https://developer.sparrowdesk.com/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current account from SparrowDesk. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in SparrowDesk. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from SparrowDesk. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from SparrowDesk. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in SparrowDesk. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a conversation in SparrowDesk. |
| [Delete Conversation](actions/delete-conversation.md) | delete | Deletes an existing conversation from SparrowDesk. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from SparrowDesk. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from SparrowDesk. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in SparrowDesk. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Field](actions/create-conversation-field.md) | create | Creates a conversation field in SparrowDesk. |
| [Get Conversation Field](actions/get-conversation-field.md) | read | Retrieves a conversation field from SparrowDesk. |
| [List Contact Fields](actions/list-contact-fields.md) | read | Retrieves contact fields from SparrowDesk. |
| [List Conversation Fields](actions/list-conversation-fields.md) | read | Retrieves conversation fields from SparrowDesk. |
| [Update Conversation Field](actions/update-conversation-field.md) | update | Updates an existing conversation field in SparrowDesk. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Contacts](actions/bulk-create-contacts.md) | create | Creates contacts in bulk in SparrowDesk. |
| [Get Bulk Job Status](actions/get-bulk-job-status.md) | read | Retrieves bulk job status from SparrowDesk. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation Reply](actions/add-conversation-reply.md) | create | Creates a conversation reply in SparrowDesk. |
| [List Conversation Replies](actions/list-conversation-replies.md) | read | Retrieves conversation replies from SparrowDesk. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from SparrowDesk. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves members from SparrowDesk. |

