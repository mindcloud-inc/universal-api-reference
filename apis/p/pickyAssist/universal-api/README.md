# <img src="https://images.mindcloud.co/apps/icons/picky-assist_1775575013705.png" alt="Picky Assist logo" width="28" height="28"> Picky Assist: Universal API

Picky Assist helps businesses automate customer communication across modern messaging channels like WhatsApp, Email, Instagram, and Facebook Messenger.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pickyAssist/latest
- **Category:** Marketing
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pickyassist.com
- **Vendor API docs:** https://help.pickyassist.com/api-documentation-v2/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read |  |

### Contact Message

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Contacts](actions/sending-contacts.md) | create |  |

### Delivery Report

| Action | Operation | Description |
| --- | --- | --- |
| [Delivery Report](actions/delivery-report.md) | read |  |

### Device Status

| Action | Operation | Description |
| --- | --- | --- |
| [Fetching Device Status API](actions/fetching-device-status-api.md) | read |  |

### Document Message

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Dynamic Document with Dynamic Message](actions/sending-dynamic-document-with-dynamic-message.md) | create |  |
| [Sending Static Document with Dynamic Message](actions/sending-static-document-with-dynamic-message.md) | create |  |

### Group Media Message

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Media Files](actions/sending-media-files.md) | create |  |

### Group Message

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Text Message](actions/sending-text-message.md) | create |  |
| [Sending Text Message with Mention](actions/sending-text-message-with-mention.md) | create |  |

### Interactive Message

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Interactive Buttons Image with Call 2 Action URL](actions/sending-interactive-buttons-image-with-call2-action-url.md) | create |  |
| [Sending Interactive Buttons Text with Quick Replies](actions/sending-interactive-buttons-text-with-quick-replies.md) | create |  |
| [Sending Interactive Buttons URL & Phone Number](actions/sending-interactive-buttons-url-phone-number.md) | create |  |

### Location Message

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Location](actions/sending-location.md) | create |  |

### Media Message

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Dynamic Image with Personalised Text](actions/sending-dynamic-image-with-personalised-text.md) | create |  |
| [Sending Media Messages - Image Static Caption](actions/sending-media-messages-image-static-caption.md) | create |  |
| [Sending Media Messages - Image With Dynamic Caption](actions/sending-media-messages-image-with-dynamic-caption.md) | create |  |
| [Sending Static Image with Dynamic Message](actions/sending-static-image-with-dynamic-message.md) | create |  |

### Message Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Sending Bulk Messages](actions/sending-bulk-messages.md) | create |  |
| [Sending Dynamic Messages](actions/sending-dynamic-messages.md) | create |  |

### Template Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status of All Templates](actions/get-status-of-all-templates.md) | read |  |
| [Template API Status with Template ID](actions/template-api-status-with-template-id.md) | read |  |

### Two Step Verification

| Action | Operation | Description |
| --- | --- | --- |
| [2 Step Verification Disable](actions/step-verification-disable.md) | update |  |
| [2 Step Verification Enable](actions/step-verification-enable.md) | update |  |

### Whatsapp Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Admin](actions/add-group-admin.md) | update |  |
| [Create Group](actions/create-group.md) | create |  |
| [Fetch Group Details](actions/fetch-group-details.md) | read |  |
| [Group Delete Actions](actions/group-delete-actions.md) | delete |  |
| [Update Group Info](actions/update-group-info.md) | update |  |

### Whatsapp Group Invite Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate New Invite Link](actions/generate-new-invite-link.md) | update |  |

### Whatsapp Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Group Members / Admin](actions/remove-group-members-admin.md) | delete |  |

### Whatsapp Profile

| Action | Operation | Description |
| --- | --- | --- |
| [WhatsApp Profile API](actions/whats-app-profile-api.md) | update |  |

### Whatsapp Template

| Action | Operation | Description |
| --- | --- | --- |
| [Template API Request - Document](actions/template-api-request-document.md) | create |  |
| [Template API Request - Image](actions/template-api-request-image.md) | create |  |
| [Template API Request - Text](actions/template-api-request-text.md) | create |  |

