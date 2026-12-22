# <img src="https://images.mindcloud.co/apps/icons/superchat_1774453365208.png" alt="Superchat logo" width="28" height="28"> Superchat: Universal API

Manage contacts, conversations, templates, files, and multichannel messages in Superchat.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/superchat/latest
- **Category:** Communication / Team Messaging
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://superchat.com
- **Vendor API docs:** https://developers.superchat.com/reference/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superchat/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Superchat by ID. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from a Superchat workspace. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Superchat. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Superchat. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Superchat by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Superchat workspace. |
| [List Contacts for Contact List](actions/list-contacts-for-contact-list.md) | read | Retrieves contacts for a Superchat contact list. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Superchat by any field. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Superchat. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact to Contact List](actions/add-contact-to-contact-list.md) | create | Adds a contact to a Superchat contact list. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from Superchat by ID. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from a Superchat workspace. |
| [List Contact Lists for Contact](actions/list-contact-lists-for-contact.md) | read | Retrieves contact lists for a Superchat contact. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Superchat by ID. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from a Superchat workspace. |
| [List Conversations for Contact](actions/list-conversations-for-contact.md) | read | Retrieves conversations for a Superchat contact. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in Superchat. |

### Custom Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Attributes](actions/list-custom-attributes.md) | read | Retrieves custom contact attributes from Superchat. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a file from Superchat by ID. |
| [List Files](actions/list-files.md) | read | Retrieves files from a Superchat workspace. |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Superchat. |

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbox](actions/get-inbox.md) | read | Retrieves an inbox from Superchat by ID. |
| [List Inboxes](actions/list-inboxes.md) | read | Retrieves inboxes from a Superchat workspace. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Label](actions/get-label.md) | read | Retrieves a label from Superchat by ID. |
| [List Labels](actions/list-labels.md) | read | Retrieves all conversation labels from Superchat. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create | Sends a message to a contact in Superchat. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Superchat. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Superchat. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Superchat by ID. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from a Superchat workspace. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Superchat. |

### Template Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Folder](actions/create-template-folder.md) | create | Creates a new template folder in Superchat. |
| [List Template Folders](actions/list-template-folders.md) | read | Retrieves all template folders from Superchat. |
| [Update Template Folder](actions/update-template-folder.md) | update | Updates an existing template folder in Superchat. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves current user details from Superchat. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Superchat by ID. |
| [List Users](actions/list-users.md) | read | Retrieves users from a Superchat workspace. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Superchat. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from a Superchat workspace. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Superchat. |

