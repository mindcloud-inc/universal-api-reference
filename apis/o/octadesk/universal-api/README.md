# <img src="https://images.mindcloud.co/apps/icons/octadesk_1775578728287.png" alt="Octadesk logo" width="28" height="28"> Octadesk: Universal API

Octadesk: Centralize conversations, automate support, and manage tickets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/octadesk/latest
- **Category:** Support / Ticketing
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.octadesk.com
- **Vendor API docs:** https://developers.octadesk.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Key](actions/check-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/check-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Key](actions/check-api-key.md) | read | Checks whether an Octadesk API key is valid. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from Octadesk by ID. |
| [List Chats](actions/list-chats.md) | read | Retrieves chats from Octadesk. |

### Chat Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Chat Events](actions/list-chat-events.md) | read | Retrieves events from an Octadesk chat. |

### Chat Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves messages from an Octadesk chat. |
| [Send Chat Message](actions/send-chat-message.md) | create | Creates a message in an Octadesk chat. |

### Chat Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Chat Templates](actions/list-chat-templates.md) | read | Retrieves chat message templates from Octadesk. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Octadesk. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Octadesk by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Octadesk. |
| [Replace Contact](actions/replace-contact.md) | update | Replaces an existing contact in Octadesk. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Octadesk. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Octadesk. |

### Survey Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Submissions](actions/list-survey-submissions.md) | read | Retrieves survey submissions from Octadesk. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Tags](actions/list-ticket-tags.md) | read | Retrieves ticket tags from Octadesk. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from Octadesk. |

### Ticket Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Channels](actions/list-ticket-channels.md) | read | Retrieves ticket channels from Octadesk. |

### Ticket Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Forms](actions/list-ticket-forms.md) | read | Retrieves ticket forms from Octadesk. |

### Ticket Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Groups](actions/list-ticket-groups.md) | read | Retrieves ticket groups from Octadesk. |

### Ticket Interaction

| Action | Operation | Description |
| --- | --- | --- |
| [Search Ticket Interactions](actions/search-ticket-interactions.md) | read | Finds ticket interactions in Octadesk. |

### Ticket Priority

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Priorities](actions/list-ticket-priorities.md) | read | Retrieves ticket priorities from Octadesk. |

### Ticket Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Statuses](actions/list-ticket-statuses.md) | read | Retrieves ticket statuses from Octadesk. |

### Ticket Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Types](actions/list-ticket-types.md) | read | Retrieves ticket types from Octadesk. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from Octadesk by number. |
| [List Ticket Interactions](actions/list-ticket-interactions.md) | read | Retrieves interactions for an Octadesk ticket. |

### Whatsapp Number

| Action | Operation | Description |
| --- | --- | --- |
| [List WhatsApp Numbers](actions/list-whatsapp-numbers.md) | read | Retrieves WhatsApp numbers from Octadesk. |

