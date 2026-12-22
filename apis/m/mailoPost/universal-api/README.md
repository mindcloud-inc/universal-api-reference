# <img src="https://images.mindcloud.co/apps/icons/mailo-post_1776786931924.png" alt="MailoPost logo" width="28" height="28"> MailoPost: Universal API

MailoPost is an email marketing and transactional email service for managing recipient lists, templates, campaigns, organizations, message webhooks, and account balance through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailoPost/latest
- **Category:** Communication / Email Communications
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailopost.ru
- **Vendor API docs:** https://mailopost.ru/api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves account balance details from MailoPost. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in MailoPost. |
| [Deliver Campaign](actions/deliver-campaign.md) | update | Delivers a MailoPost campaign immediately. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from MailoPost. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from MailoPost. |
| [Schedule Campaign](actions/schedule-campaign.md) | update | Schedules a MailoPost campaign for delivery. |

### Email Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Message](actions/get-email-message.md) | read | Retrieves an email message from MailoPost. |
| [Send Email Message](actions/send-email-message.md) | create | Sends an email message in MailoPost. |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Template](actions/create-email-template.md) | create | Creates a new email template in MailoPost. |
| [Get Email Template](actions/get-email-template.md) | read | Retrieves an email template from MailoPost. |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves email templates from MailoPost. |
| [Submit Email Template For Moderation](actions/submit-email-template-for-moderation.md) | update | Submits an email template for moderation in MailoPost. |

### Message Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message Webhook](actions/create-message-webhook.md) | create | Creates a new message webhook in MailoPost. |
| [Delete Message Webhook](actions/delete-message-webhook.md) | delete | Deletes an existing message webhook from MailoPost. |
| [Get Message Webhook](actions/get-message-webhook.md) | read | Retrieves a message webhook from MailoPost. |
| [List Message Webhooks](actions/list-message-webhooks.md) | read | Retrieves message webhooks from MailoPost. |
| [Update Message Webhook](actions/update-message-webhook.md) | update | Updates an existing message webhook in MailoPost. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in MailoPost. |
| [Get Current Organization](actions/get-current-organization.md) | read | Retrieves the current organization from MailoPost. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from MailoPost. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from MailoPost. |
| [Set Current Organization](actions/set-current-organization.md) | update | Sets the current organization in MailoPost. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in MailoPost. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create | Creates a new recipient in a MailoPost list. |
| [Get Recipient](actions/get-recipient.md) | read | Retrieves a recipient from a MailoPost list. |
| [List Recipients](actions/list-recipients.md) | read | Retrieves recipients from a MailoPost list. |
| [Search Recipients](actions/search-recipients.md) | read | Finds recipients in MailoPost by email address. |
| [Update Recipient](actions/update-recipient.md) | update | Updates an existing recipient in a MailoPost list. |

### Recipient Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Recipients](actions/import-recipients.md) | create | Imports recipients into a MailoPost list. |

### Recipient List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient List](actions/create-recipient-list.md) | create | Creates a new recipient list in MailoPost. |
| [Get Recipient List](actions/get-recipient-list.md) | read | Retrieves a recipient list from MailoPost. |
| [List Recipient Lists](actions/list-recipient-lists.md) | read | Retrieves recipient lists from MailoPost. |
| [Update Recipient List](actions/update-recipient-list.md) | update | Updates an existing recipient list in MailoPost. |

### Recipient List Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient List Parameter](actions/create-recipient-list-parameter.md) | create | Creates a new recipient list parameter in MailoPost. |
| [List Recipient List Parameters](actions/list-recipient-list-parameters.md) | read | Retrieves recipient list parameters from MailoPost. |
| [Update Recipient List Parameter](actions/update-recipient-list-parameter.md) | update | Updates an existing recipient list parameter in MailoPost. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from MailoPost. |

### Template Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email Template Message](actions/send-email-template-message.md) | create | Sends an email from a MailoPost template. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read | Retrieves message webhook events from MailoPost. |

### Webhook Message Kind

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Message Kinds](actions/list-webhook-message-kinds.md) | read | Retrieves message webhook kinds from MailoPost. |

