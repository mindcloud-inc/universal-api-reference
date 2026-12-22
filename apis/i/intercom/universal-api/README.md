# <img src="https://images.mindcloud.co/apps/icons/intercom-logo-black-and-white-2_1773337075274.png" alt="Intercom logo" width="28" height="28"> Intercom: Universal API

Manage contacts, conversations, tickets, and customer messaging

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/intercom/latest
- **Category:** Support / Ticketing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.intercom.com
- **Vendor API docs:** https://developers.intercom.com/docs/references/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intercom/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

## Actions (31)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Contact](actions/archive-contact.md) | update |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Get Contact By External ID](actions/get-contact-by-external-id.md) | read |  |
| [List Contact Companies](actions/list-contact-companies.md) | read |  |
| [List Contact Segments](actions/list-contact-segments.md) | read |  |
| [List Contact Subscriptions](actions/list-contact-subscriptions.md) | read |  |
| [List Contact Tags](actions/list-contact-tags.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Merge Contact](actions/merge-contact.md) | update |  |
| [Search Contacts](actions/search-contacts.md) | read |  |
| [Unarchive Contact](actions/unarchive-contact.md) | update |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Contact To Conversation](actions/attach-contact-to-conversation.md) | update |  |
| [Convert Conversation To Ticket](actions/convert-conversation-to-ticket.md) | update |  |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Delete Conversation](actions/delete-conversation.md) | delete |  |
| [List Conversations](actions/list-conversations.md) | read |  |
| [Manage Conversation Part](actions/manage-conversation.md) | update |  |
| [Redact Conversation](actions/redact-conversation.md) | update |  |
| [Reply Conversation](actions/reply-conversation.md) | update |  |
| [Retrieve Conversation](actions/retrieve-conversation.md) | read |  |
| [Search Conversations](actions/search-conversations.md) | read |  |
| [Update Conversation](actions/update-conversation.md) | update |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create |  |
| [Delete Ticket](actions/delete-ticket.md) | delete |  |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [Reply Ticket](actions/reply-ticket.md) | update |  |
| [Search Tickets](actions/search-tickets.md) | read |  |
| [Update Ticket](actions/update-ticket.md) | update |  |

