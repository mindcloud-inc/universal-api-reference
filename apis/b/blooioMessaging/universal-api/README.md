# <img src="https://images.mindcloud.co/apps/icons/blooio-messaging_1775857134313.png" alt="Blooio Messaging logo" width="28" height="28"> Blooio Messaging: Universal API

Send and manage iMessage and SMS with Blooio's API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blooioMessaging/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://blooio.com
- **Vendor API docs:** https://docs.blooio.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Authentication Context](actions/get-current-authentication-context.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-current-authentication-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Tags](actions/add-contact-tags.md) | update | Adds tags to a contact in Blooio Messaging. |
| [Check Contact Capabilities](actions/check-contact-capabilities.md) | read | Retrieves contact capabilities from Blooio Messaging. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Blooio Messaging. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Blooio Messaging. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Blooio Messaging. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves contact tags from Blooio Messaging. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Blooio Messaging. |
| [Remove Contact Tag](actions/remove-contact-tag.md) | delete | Removes a tag from a contact in Blooio Messaging. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Blooio Messaging. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Blooio Messaging. |
| [Delete Group](actions/delete-group.md) | delete | Deletes a group from Blooio Messaging. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Blooio Messaging. |
| [List Group Members](actions/list-group-members.md) | read | Retrieves group members from Blooio Messaging. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Blooio Messaging. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Blooio Messaging. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Blooio Messaging. |
| [Get Message Status](actions/get-message-status.md) | read | Retrieves a message status from Blooio Messaging. |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves messages from a Blooio Messaging chat. |
| [Send Message](actions/send-message.md) | create | Sends a message in a Blooio Messaging chat. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [List Numbers](actions/list-numbers.md) | read | Retrieves numbers from Blooio Messaging. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Authentication Context](actions/get-current-authentication-context.md) | read | Retrieves the current authentication context from Blooio Messaging. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Blooio Messaging. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Blooio Messaging. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Blooio Messaging. |

