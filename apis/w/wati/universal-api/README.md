# <img src="https://images.mindcloud.co/apps/icons/wati_1773257278318.png" alt="Wati logo" width="28" height="28"> Wati: Universal API

Manage WhatsApp messages, contacts, and message templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wati/latest
- **Category:** Communication / Team Messaging
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wati.io
- **Vendor API docs:** https://docs.wati.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Message Templates](actions/list-message-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wati/actions/list-message-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Send Template Messages](actions/send-template-messages.md) | create | Sends template messages to multiple contacts in Wati. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in Wati. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Wati using optional filters. |
| [Update Contact Attributes](actions/update-contact-attributes.md) | update | Updates contact attributes for one contact in Wati. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Assign User](actions/assign-user.md) | update | Updates a conversation assignment in Wati. |

### Media File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media by File Name](actions/get-media-by-file-name.md) | read | Retrieves a media file from Wati by file name. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages by WhatsApp Number](actions/list-messages-by-whatsapp-number.md) | read | Retrieves message history for a WhatsApp number from Wati. |
| [Send File to Open Session](actions/send-file-to-open-session.md) | create | Sends a file in an open Wati session. |
| [Send Interactive Buttons Message](actions/send-interactive-buttons-message.md) | create | Sends an interactive button message in Wati. |
| [Send Interactive List Message](actions/send-interactive-list-message.md) | create | Sends an interactive list message in Wati. |
| [Send Message to Open Session](actions/send-message-to-open-session.md) | create | Sends a text message in an open Wati session. |
| [Send Template Message](actions/send-template-message.md) | create | Sends an approved WhatsApp template message through Wati. |

### Message Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Templates](actions/list-message-templates.md) | read | Retrieves available message templates from Wati. |

### Message Template Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Send Template Messages CSV](actions/send-template-messages-csv.md) | create | Sends template messages from a CSV file in Wati. |

