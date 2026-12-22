# <img src="https://images.mindcloud.co/apps/icons/images-5_1774368845254.jpeg" alt="ChatDaddy logo" width="28" height="28"> ChatDaddy: Universal API

Manage ChatDaddy contacts, messages, and WhatsApp account operations through the live Instant Messaging API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatDaddy/latest
- **Category:** Communication / Team Messaging
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chatdaddy.tech
- **Vendor API docs:** https://chatdaddy.stoplight.io/docs/openapi/7492869297330-getting-started-with-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatDaddy/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [List CRM Boards](actions/list-crm-boards.md) | read | Retrieves CRM board records from ChatDaddy. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Close Account Connection](actions/close-account-connection.md) | update | Closes a connection to a ChatDaddy account. |
| [Create Account](actions/create-account.md) | create | Creates a new account in ChatDaddy. |
| [Delete Account](actions/delete-account.md) | delete | Enqueues deletion of an account in ChatDaddy. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves connected account records from ChatDaddy. |
| [Open Account Connection](actions/open-account-connection.md) | update | Opens a connection to a ChatDaddy account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Check Contact Exists](actions/check-contact-exists.md) | read | Checks whether a contact exists in ChatDaddy. |
| [Create Contacts](actions/create-contacts.md) | create | Creates or updates contacts in ChatDaddy. |
| [Delete Contacts](actions/delete-contacts.md) | delete | Deletes one or more existing contacts from ChatDaddy. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from your ChatDaddy account. |
| [Update Contacts](actions/update-contacts.md) | update | Updates one or more existing contacts in ChatDaddy. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Chats](actions/list-chats.md) | read | Retrieves chat records from your ChatDaddy account. |
| [Update Chat](actions/update-chat.md) | update | Updates an existing chat in ChatDaddy. |
| [Update Chat Presence](actions/update-chat-presence.md) | update | Updates a chat's presence in ChatDaddy. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in ChatDaddy. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from ChatDaddy. |
| [List Tags](actions/list-tags.md) | read | Retrieves tag records from your ChatDaddy account. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in ChatDaddy. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from ChatDaddy. |
| [Get Bulk Messages](actions/get-bulk-messages.md) | read | Retrieves bulk message records from ChatDaddy. |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves messages from a chat in ChatDaddy. |
| [Search Messages](actions/search-messages.md) | read | Finds message records in your ChatDaddy account. |
| [Send Message](actions/send-message.md) | create | Sends a message to a ChatDaddy chat. |
| [Send Message to Chats](actions/send-message-to-chats.md) | create | Sends a message to one or more ChatDaddy chats. |
| [Update Message](actions/update-message.md) | update | Updates an existing message or note in ChatDaddy. |
| [Update Messages in Bulk](actions/update-messages-in-bulk.md) | update | Performs bulk actions on messages in ChatDaddy. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Ticket](actions/create-crm-ticket.md) | create | Creates a new CRM ticket in ChatDaddy. |
| [Delete CRM Ticket](actions/delete-crm-ticket.md) | delete | Deletes an existing CRM ticket from ChatDaddy. |
| [List CRM Tickets](actions/list-crm-tickets.md) | read | Retrieves CRM ticket records from ChatDaddy. |
| [Update CRM Ticket](actions/update-crm-ticket.md) | update | Updates an existing CRM ticket in ChatDaddy. |

