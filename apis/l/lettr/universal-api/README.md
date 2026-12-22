# <img src="https://images.mindcloud.co/apps/icons/lettr-icon_1775679282830.png" alt="Lettr logo" width="28" height="28"> Lettr: Universal API

Send transactional and scheduled emails, manage domains, templates, and webhooks with the Lettr REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lettr/latest
- **Category:** Communication / Email Communications
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lettr.com
- **Vendor API docs:** https://docs.lettr.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Auth Check](actions/auth-check.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lettr/actions/auth-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create |  |
| [Delete Domain](actions/delete-domain.md) | delete |  |
| [Get Domain](actions/get-domain.md) | read |  |
| [List Domains](actions/list-domains.md) | read |  |
| [Verify Domain](actions/verify-domain.md) | update |  |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [Delete Template](actions/delete-template.md) | delete |  |
| [Get Template](actions/get-template.md) | read |  |
| [Get Template Merge Tags](actions/get-template-merge-tags.md) | read |  |
| [Get Template Merge Tags By Version](actions/get-template-merge-tags-by-version.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |
| [Update Template](actions/update-template.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Detail](actions/get-email-detail.md) | read |  |
| [Send Email](actions/send-email.md) | create |  |
| [Send HTML Email](actions/send-html-email.md) | create |  |
| [Send Template Email](actions/send-template-email.md) | create |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Bounce Events](actions/list-bounce-events.md) | read |  |
| [List Delivery Events](actions/list-delivery-events.md) | read |  |
| [List Email Events](actions/list-email-events.md) | read |  |
| [List Email Events For Transmission](actions/list-email-events-for-transmission.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduled Email](actions/cancel-scheduled-email.md) | delete |  |
| [Get Scheduled Email](actions/get-scheduled-email.md) | read |  |
| [Schedule Email](actions/schedule-email.md) | create |  |
| [Schedule HTML Email](actions/schedule-html-email.md) | create |  |
| [Schedule Template Email](actions/schedule-template-email.md) | create |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Auth Check](actions/auth-check.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

