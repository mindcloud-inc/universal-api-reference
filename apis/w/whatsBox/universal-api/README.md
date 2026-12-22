# <img src="https://images.mindcloud.co/apps/icons/whats-box_1774907537973.png" alt="WhatsBox logo" width="28" height="28"> WhatsBox: Universal API

Manage WhatsApp conversations, broadcasts, templates, contacts, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whatsBox/latest
- **Category:** Communication / Team Messaging
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.whatsbox.io
- **Vendor API docs:** https://api.whatsbox.io/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Organization](actions/get-my-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whatsBox/actions/get-my-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves connected WhatsApp phone numbers from WhatsBox. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in WhatsBox. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from WhatsBox. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from WhatsBox. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves all contact lists from WhatsBox. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in WhatsBox. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Media Message](actions/send-media-message.md) | create | Sends a media message from WhatsBox within the 24-hour window. |
| [Send Template Message](actions/send-template-message.md) | create | Sends an approved template message from WhatsBox. |
| [Send Text Message](actions/send-text-message.md) | create | Sends a text message from WhatsBox within the 24-hour window. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Organization](actions/get-my-organization.md) | read | Retrieves your organization details from WhatsBox. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Check Service Health](actions/check-service-health.md) | read |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a WhatsApp template from WhatsBox. |
| [List Templates](actions/list-templates.md) | read | Retrieves all message templates from WhatsBox. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves all team members from WhatsBox. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes an existing webhook subscription from WhatsBox. |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read | Retrieves a webhook subscription from WhatsBox. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves all webhook subscriptions from WhatsBox. |
| [Upsert Webhook Subscription](actions/upsert-webhook-subscription.md) | create | Creates or updates a webhook subscription in WhatsBox. |

