# <img src="https://images.mindcloud.co/apps/icons/mailer-send_1773868062551.png" alt="MailerSend logo" width="28" height="28"> MailerSend: Universal API

Transactional email and SMS platform for sending, tracking, and managing domains, identities, templates, recipients, and delivery events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailerSend/latest
- **Category:** Communication / Email Communications
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailersend.com
- **Vendor API docs:** https://developers.mailersend.com/api/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (28)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read |  |
| [List Activity](actions/list-activity.md) | read |  |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Domain](actions/add-domain.md) | create |  |
| [Delete Domain](actions/delete-domain.md) | delete |  |
| [Get Domain](actions/get-domain.md) | read |  |
| [Get Domain DNS Records](actions/get-domain-dns-records.md) | read |  |
| [Get Domain Verification Status](actions/get-domain-verification-status.md) | read |  |
| [List Domains](actions/list-domains.md) | read |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Email Status](actions/get-bulk-email-status.md) | read |  |
| [Send Email](actions/send-email.md) | create |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics By Country](actions/get-analytics-by-country.md) | read |  |
| [Get Analytics By Date](actions/get-analytics-by-date.md) | read |  |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recipient](actions/get-recipient.md) | read |  |
| [List Domain Recipients](actions/list-domain-recipients.md) | read |  |
| [List Recipients](actions/list-recipients.md) | read |  |

### Sender Identity

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sender Identity](actions/delete-sender-identity.md) | delete |  |
| [Get Sender Identity](actions/get-sender-identity.md) | read |  |
| [List Sender Identities](actions/list-sender-identities.md) | read |  |
| [Update Sender Identity](actions/update-sender-identity.md) | update |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

