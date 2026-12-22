# <img src="https://images.mindcloud.co/apps/icons/691a49c3e6f5e0ff6c8d57a8-logo-small-11_1775043660820.png" alt="Heyy logo" width="28" height="28"> Heyy: Universal API

Heyy lets teams manage WhatsApp conversations, contacts, broadcasts, automations, labels, files, webhooks, and workspace configuration through the Heyy API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/heyy/latest
- **Category:** Communication / Team Messaging
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.heyy.io
- **Vendor API docs:** https://docs.heyy.io/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Business](actions/get-business.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyy/actions/get-business/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Api Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Webhook](actions/create-api-webhook.md) | create | Creates a new API webhook in Heyy. |
| [Delete API Webhook](actions/delete-api-webhook.md) | delete | Deletes an existing API webhook from Heyy. |
| [List API Webhooks](actions/list-api-webhooks.md) | read | Retrieves API webhooks from a Heyy workspace. |
| [Update API Webhook](actions/update-api-webhook.md) | update | Updates an existing API webhook in Heyy. |

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attribute](actions/create-attribute.md) | create | Creates a new attribute in Heyy. |
| [Delete Attribute](actions/delete-attribute.md) | delete | Deletes an existing attribute from Heyy. |
| [List Attributes](actions/list-attributes.md) | read | Retrieves attributes from a Heyy workspace. |

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [List Automations](actions/list-automations.md) | read | Retrieves automations from a Heyy channel. |
| [Trigger Automation](actions/trigger-automation.md) | create | Triggers an automation in a Heyy channel. |

### Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Create Broadcast](actions/create-broadcast.md) | create | Creates a new broadcast in a Heyy channel. |
| [Delete Broadcast](actions/delete-broadcast.md) | delete | Deletes an existing broadcast from a Heyy channel. |
| [Get Broadcast by ID](actions/get-broadcast-by-id.md) | read | Retrieves a broadcast by ID from Heyy. |
| [List Broadcasts](actions/list-broadcasts.md) | read | Retrieves broadcasts from a Heyy channel. |
| [Start Broadcast](actions/start-broadcast.md) | update | Starts a broadcast in a Heyy channel. |
| [Update Broadcast](actions/update-broadcast.md) | update | Updates an existing broadcast in a Heyy channel. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel by ID](actions/get-channel-by-id.md) | read | Retrieves a channel by ID from Heyy. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from a Heyy workspace. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat by ID](actions/get-chat-by-id.md) | read | Retrieves a chat by ID from Heyy. |
| [List Chats](actions/list-chats.md) | read | Retrieves chats from a Heyy channel. |
| [Update Chat](actions/update-chat.md) | update | Updates an existing chat in a Heyy channel. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Attribute](actions/add-contact-attribute.md) | update | Adds an attribute to a contact in Heyy. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Heyy. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Heyy. |
| [Get Contact by ID](actions/get-contact-by-id.md) | read | Retrieves a contact by ID from Heyy. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Heyy workspace. |
| [Remove Contact Attribute](actions/remove-contact-attribute.md) | update | Removes an attribute from a contact in Heyy. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Heyy. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to a Heyy workspace. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Heyy. |
| [Delete Label](actions/delete-label.md) | delete | Deletes an existing label from Heyy. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from a Heyy workspace. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send WhatsApp Message](actions/send-whats-app-message.md) | create | Sends a WhatsApp message from a Heyy channel. |

### Message Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Templates](actions/list-message-templates.md) | read | Retrieves message templates from a Heyy workspace. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Add Recipients To Broadcast](actions/add-recipients-to-broadcast.md) | update | Adds recipients to a broadcast in Heyy. |
| [List Broadcast Recipients](actions/list-broadcast-recipients.md) | read | Retrieves broadcast recipients from a Heyy channel. |
| [Remove Recipients From Broadcast](actions/remove-recipients-from-broadcast.md) | update | Removes recipients from a broadcast in Heyy. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business](actions/get-business.md) | read | Retrieves business details for a Heyy workspace. |

