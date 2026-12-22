# <img src="https://images.mindcloud.co/apps/icons/smart-sender_1775660226869.png" alt="Smart Sender logo" width="28" height="28"> Smart Sender: Universal API

Manage chats, contacts, channels, messages, variables, funnels, tags, and products in Smart Sender

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartSender/latest
- **Category:** Marketing
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smartsender.com
- **Vendor API docs:** https://smartsendereu.atlassian.net/wiki/spaces/docsru/pages/1705902128/API-kuvaus

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (35)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Smart Sender. |
| [List Channels](actions/list-channels.md) | read | Retrieves project channels from Smart Sender. |
| [Update Channel](actions/update-channel.md) | update | Updates a channel's activity status in Smart Sender. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Chat](actions/assign-chat.md) | update | Assigns a chat to an operator in Smart Sender. |
| [Close Chat](actions/close-chat.md) | update | Closes a chat in Smart Sender. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from Smart Sender. |
| [Get Contact Chat](actions/get-contact-chat.md) | read | Retrieves a contact's chat from Smart Sender. |
| [List Chats](actions/list-chats.md) | read | Retrieves project chats from Smart Sender. |
| [Mark Chat Read](actions/mark-chat-read.md) | update | Marks a chat as read in Smart Sender. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Smart Sender. |
| [Get Contact Info](actions/get-contact-info.md) | read | Retrieves simplified contact details from Smart Sender. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves project contacts from Smart Sender. |
| [Merge Contacts](actions/merge-contacts.md) | update | Merges one contact into another in Smart Sender. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Smart Sender by keyword. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Smart Sender. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Fire Contact Event](actions/fire-contact-event.md) | create | Triggers an event for a contact in Smart Sender. |

### Funnel

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Funnel](actions/add-contact-funnel.md) | create | Adds a funnel subscription to a contact in Smart Sender. |
| [List Contact Funnels](actions/list-contact-funnels.md) | read | Retrieves funnel subscriptions for a contact in Smart Sender. |
| [Remove Contact Funnel](actions/remove-contact-funnel.md) | delete | Removes a funnel subscription from a contact in Smart Sender. |

### Gate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel Gate](actions/create-channel-gate.md) | create | Creates a channel gateway in Smart Sender, or returns the existing one. |
| [Get Contact Gates](actions/get-contact-gates.md) | read | Retrieves a contact's available communication channels from Smart Sender. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves messages for a chat in Smart Sender. |
| [List Contact Messages](actions/list-contact-messages.md) | read | Retrieves messages for a contact in Smart Sender. |
| [Send Message](actions/send-message.md) | create | Sends a message to a contact in Smart Sender. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Smart Sender. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Smart Sender. |
| [List Products](actions/list-products.md) | read | Retrieves project products from Smart Sender. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Smart Sender. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Tag](actions/add-contact-tag.md) | create | Adds a tag to a contact in Smart Sender. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves tags for a contact in Smart Sender. |
| [Remove Contact Tag](actions/remove-contact-tag.md) | delete | Removes a tag from a contact in Smart Sender. |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Variable](actions/create-variable.md) | create | Creates a new variable in Smart Sender. |
| [Delete Variable](actions/delete-variable.md) | delete | Deletes an existing variable from Smart Sender. |
| [List Variables](actions/list-variables.md) | read | Retrieves project variables from Smart Sender. |
| [Update Variable](actions/update-variable.md) | update | Updates an existing variable in Smart Sender. |

