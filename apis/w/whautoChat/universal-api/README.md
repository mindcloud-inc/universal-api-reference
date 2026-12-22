# <img src="https://images.mindcloud.co/apps/icons/whauto-chat_1775663028790.png" alt="WhautoChat logo" width="28" height="28"> WhautoChat: Universal API

WhautoChat is an omnichannel messaging and automation platform for managing contacts, broadcasts, templates, webhooks, staff, workspaces, and channel messages through a shared REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whautoChat/latest
- **Category:** Communication / Team Messaging
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://whauto.chat
- **Vendor API docs:** https://help.whauto.chat/cloud-version/integrations/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Broadcast](actions/create-a-broadcast.md) | create | Creates a new broadcast in WhautoChat. |
| [Delete Broadcast by ID](actions/delete-broadcast-by-id.md) | delete | Deletes an existing broadcast from WhautoChat by ID. |
| [Get Broadcast by ID](actions/get-broadcast-by-id.md) | read | Retrieves a broadcast from WhautoChat by ID. |
| [Get Broadcast Logs](actions/get-broadcast-logs.md) | read | Retrieves broadcast logs from WhautoChat. |
| [List/Search Broadcasts](actions/list-search-broadcasts.md) | read | Finds broadcasts in WhautoChat. |
| [Update Broadcast by ID](actions/update-broadcast-by-id.md) | update | Updates an existing broadcast in WhautoChat by ID. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags to Contact](actions/add-tags-to-contact.md) | update | Adds tags to a contact in WhautoChat. |
| [Create New Contact](actions/create-new-contact.md) | create | Creates a new contact in WhautoChat. |
| [Delete Contact by ID](actions/delete-contact-by-id.md) | delete | Deletes an existing contact from WhautoChat by ID. |
| [Get Contact by ID](actions/get-contact-by-id.md) | read | Retrieves a contact from WhautoChat by ID. |
| [Remove Tags from Contact](actions/remove-tags-from-contact.md) | update | Removes tags from a contact in WhautoChat. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in WhautoChat. |
| [Update Contact by ID](actions/update-contact-by-id.md) | update | Updates an existing contact in WhautoChat by ID. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Instagram Template Message](actions/send-instagram-template-message.md) | create | Sends an Instagram template message from WhautoChat. |
| [Send Instagram Text Message](actions/send-instagram-text-message.md) | create | Sends an Instagram text message from WhautoChat. |
| [Send Messenger Media Message](actions/send-messenger-media-message.md) | create | Sends a Messenger media message from WhautoChat. |
| [Send Messenger Template Message](actions/send-messenger-template-message.md) | create | Sends a Messenger template message from WhautoChat. |
| [Send Messenger Text Message](actions/send-messenger-text-message.md) | create | Sends a Messenger text message from WhautoChat. |
| [Send Telegram Template Message](actions/send-telegram-template-message.md) | create | Sends a Telegram template message from WhautoChat. |
| [Send WhatsApp Media Message](actions/send-whats-app-media-message.md) | create | Sends a WhatsApp media message from WhautoChat. |
| [Send WhatsApp Template Message](actions/send-whats-app-template-message.md) | create | Sends a WhatsApp template message from WhautoChat. |
| [Send WhatsApp Text Message](actions/send-whats-app-text-message.md) | create | Sends a WhatsApp text message from WhautoChat. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Segment](actions/create-a-segment.md) | create | Creates a new segment in WhautoChat. |
| [Delete Segment by ID](actions/delete-segment-by-id.md) | delete | Deletes an existing segment from WhautoChat by ID. |
| [Get Segment by ID](actions/get-segment-by-id.md) | read | Retrieves a segment from WhautoChat by ID. |
| [List/Search Segments](actions/list-search-segments.md) | read | Finds segments in WhautoChat. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Webhook](actions/create-a-webhook.md) | create | Creates a new webhook in WhautoChat. |
| [Delete a Webhook](actions/delete-a-webhook.md) | delete | Deletes an existing webhook from WhautoChat. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from WhautoChat. |
| [Update a Webhook](actions/update-a-webhook.md) | update | Updates an existing webhook in WhautoChat. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Contact Tag](actions/create-a-contact-tag.md) | create | Creates a new contact tag in WhautoChat. |
| [Get Contact Tag by ID](actions/get-contact-tag-by-id.md) | read | Retrieves a contact tag from WhautoChat by ID. |
| [List/Search Contact Tags](actions/list-search-contact-tags.md) | read | Finds contact tags in WhautoChat. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create WhatsApp Template](actions/create-whats-app-template.md) | create | Creates a new WhatsApp template in WhautoChat. |
| [Get WhatsApp Template by ID](actions/get-whats-app-template-by-id.md) | read | Retrieves a WhatsApp template from WhautoChat by ID. |
| [List WhatsApp Templates](actions/list-whats-app-templates.md) | read | Retrieves WhatsApp templates from WhautoChat. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Staff by ID](actions/get-staff-by-id.md) | read | Retrieves a staff member from WhautoChat by ID. |
| [List/Search Staff](actions/list-search-staff.md) | read | Finds staff members in WhautoChat. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace by ID](actions/get-workspace-by-id.md) | read | Retrieves a workspace from WhautoChat by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from WhautoChat. |

