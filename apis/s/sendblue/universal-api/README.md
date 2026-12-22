# <img src="https://images.mindcloud.co/apps/icons/sendblue_1773434055828.png" alt="Sendblue logo" width="28" height="28"> Sendblue: Universal API

Send messages, manage contacts, and receive webhooks with Sendblue

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendblue/latest
- **Category:** Communication / Team Messaging
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sendblue.com
- **Vendor API docs:** https://docs.sendblue.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "+14155550123"
  }
}'
```

## Actions (25)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Sendblue. |
| [Create Multiple Contacts](actions/create-multiple-contacts.md) | create | Creates multiple contacts in Sendblue. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Sendblue. |
| [Delete Multiple Contacts](actions/delete-multiple-contacts.md) | delete | Deletes multiple contacts from Sendblue. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Sendblue by phone number. |
| [Get Contact Count](actions/get-contact-count.md) | read | Retrieves the contact count from Sendblue. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Sendblue. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Sendblue. |
| [Verify Contact](actions/verify-contact.md) | create | Sends a verification message to a contact in Sendblue. |

### Group Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Group Message](actions/send-group-message.md) | create | Sends a group message through Sendblue. |

### Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Phone Number](actions/lookup-phone-number.md) | read | Determines whether a phone number supports iMessage or SMS. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Direct File Upload](actions/direct-file-upload.md) | create | Uploads a file to Sendblue for iMessage attachments. |
| [Upload Media Object](actions/upload-media-object.md) | create | Uploads a media object to Sendblue. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete | Soft deletes a message from Sendblue. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Sendblue by ID. |
| [Get Message Status](actions/get-message-status.md) | read | Retrieves the status of a message from Sendblue. |
| [List Messages](actions/list-messages.md) | read | Retrieves a list of messages from Sendblue. |
| [Send Message](actions/send-message.md) | create | Sends a message through Sendblue. |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Send Reaction](actions/send-reaction.md) | create | Sends an iMessage reaction through Sendblue. |

### Read Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Send Read Receipt](actions/send-read-receipt.md) | create | Sends a read receipt through Sendblue. |

### Typing Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Send Typing Indicator](actions/send-typing-indicator.md) | create | Sends an iMessage typing indicator through Sendblue. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhooks](actions/add-webhooks.md) | create | Adds webhooks to Sendblue. |
| [Delete Webhooks](actions/delete-webhooks.md) | delete | Deletes webhooks from Sendblue. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Sendblue. |
| [Replace Webhooks](actions/replace-webhooks.md) | update | Replaces webhooks in Sendblue. |

