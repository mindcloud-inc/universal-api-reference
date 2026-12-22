# <img src="https://images.mindcloud.co/apps/icons/callbell_1773857736661.png" alt="Callbell logo" width="28" height="28"> Callbell: Universal API

Manage chats, contacts, channels, and WhatsApp messages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callbell/latest
- **Category:** Communication / Team Messaging
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.callbell.eu
- **Vendor API docs:** https://docs.callbell.eu/api/reference/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Auth Me](actions/get-auth-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callbell/actions/get-auth-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a specific channel from Callbell. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels for the current Callbell account. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Callbell. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Close Contact Conversation](actions/close-contact-conversation.md) | update | Closes a contact conversation in Callbell. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Callbell. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Callbell. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a specific contact from Callbell. |
| [Get Contact By Phone](actions/get-contact-by-phone.md) | read | Retrieves a Callbell contact by phone number. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts for the current Callbell account. |
| [Open Contact Conversation](actions/open-contact-conversation.md) | update | Reopens a contact conversation in Callbell. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Callbell. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create | Creates a conversation note for a Callbell contact. |
| [Get Message Status](actions/get-message-status.md) | read | Retrieves message status details from Callbell. |
| [List Contact Messages](actions/list-contact-messages.md) | read | Retrieves messages for a specific Callbell contact. |
| [Send Message](actions/send-message.md) | create | Creates a new outbound message in Callbell. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List Funnels](actions/list-funnels.md) | read | Retrieves funnels for the current Callbell account. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Status](actions/create-custom-status.md) | create | Creates a new custom status in Callbell. |
| [Delete Custom Status](actions/delete-custom-status.md) | delete | Deletes an existing custom status from Callbell. |
| [List Custom Statuses](actions/list-custom-statuses.md) | read | Retrieves custom statuses for the current Callbell account. |
| [Update Custom Status](actions/update-custom-status.md) | update | Updates an existing custom status in Callbell. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read | Retrieves current account plan details from Callbell. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Me](actions/get-auth-me.md) | read | Retrieves current authenticated user details from Callbell. |

