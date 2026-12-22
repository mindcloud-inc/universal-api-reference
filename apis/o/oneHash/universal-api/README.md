# <img src="https://images.mindcloud.co/apps/icons/onehash-icon-square_1775163745516.png" alt="OneHash logo" width="28" height="28"> OneHash: Universal API

OneHash Chat is a customer support workspace built on the Chatwoot API contract. This app wraps the authenticated account-scoped API for contacts, conversations, inboxes, teams, labels, canned responses, webhooks, and related support operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneHash/latest
- **Category:** Support / Ticketing
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://onehash.ai
- **Vendor API docs:** https://developers.chatwoot.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneHash/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from OneHash. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in OneHash. |
| [Create Contact Inbox](actions/create-contact-inbox.md) | create | Creates a contact inbox in OneHash. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from OneHash. |
| [Filter Contacts](actions/filter-contacts.md) | read | Finds contacts in OneHash using filters. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from OneHash. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from OneHash. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in OneHash by email address. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in OneHash. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Conversation](actions/assign-conversation.md) | update | Updates a conversation assignment in OneHash. |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in OneHash. |
| [Filter Conversations](actions/filter-conversations.md) | read | Finds conversations in OneHash using filters. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from OneHash. |
| [Get Conversation Counts](actions/get-conversation-counts.md) | read | Retrieves conversation counts from OneHash. |
| [List Contact Conversations](actions/list-contact-conversations.md) | read | Retrieves a contact's conversations from OneHash. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from OneHash. |
| [Toggle Conversation Priority](actions/toggle-conversation-priority.md) | update | Updates conversation priority in OneHash. |
| [Toggle Conversation Status](actions/toggle-conversation-status.md) | update | Updates conversation status in OneHash. |
| [Toggle Conversation Typing Status](actions/toggle-conversation-typing-status.md) | update | Updates conversation typing status in OneHash. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in OneHash. |
| [Update Conversation Custom Attributes](actions/update-conversation-custom-attributes.md) | update | Updates conversation custom attributes in OneHash. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation Reporting Events](actions/get-conversation-reporting-events.md) | read | Retrieves conversation reporting events from OneHash. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Labels](actions/add-contact-labels.md) | update | Updates a contact's labels in OneHash. |
| [Add Conversation Labels](actions/add-conversation-labels.md) | update | Updates a conversation's labels in OneHash. |
| [Create Label](actions/create-label.md) | create | Creates a new label in OneHash. |
| [Delete Label](actions/delete-label.md) | delete | Deletes an existing label from OneHash. |
| [Get Label](actions/get-label.md) | read | Retrieves a label from OneHash. |
| [List Contact Labels](actions/list-contact-labels.md) | read | Retrieves a contact's labels from OneHash. |
| [List Conversation Labels](actions/list-conversation-labels.md) | read | Retrieves a conversation's labels from OneHash. |
| [List Labels](actions/list-labels.md) | read | Retrieves account labels from OneHash. |
| [Update Label](actions/update-label.md) | update | Updates an existing label in OneHash. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Canned Response](actions/create-canned-response.md) | create | Creates a new canned response in OneHash. |
| [Create Conversation Message](actions/create-conversation-message.md) | create | Creates a new conversation message in OneHash. |
| [Delete Canned Response](actions/delete-canned-response.md) | delete | Deletes an existing canned response from OneHash. |
| [List Canned Responses](actions/list-canned-responses.md) | read | Retrieves canned responses from OneHash. |
| [List Conversation Messages](actions/list-conversation-messages.md) | read | Retrieves conversation messages from OneHash. |
| [Update Canned Response](actions/update-canned-response.md) | update | Updates an existing canned response in OneHash. |

