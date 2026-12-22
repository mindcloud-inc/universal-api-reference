# <img src="https://images.mindcloud.co/apps/icons/images-1_1774059473245.png" alt="Infobip logo" width="28" height="28"> Infobip: Universal API

Send and manage SMS, email, and 2FA messaging with Infobip.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/infobip/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.infobip.com/
- **Vendor API docs:** https://www.infobip.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Outbound SMS Delivery Reports](actions/get-outbound-sms-delivery-reports.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-outbound-sms-delivery-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### 2fa Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create 2FA Application](actions/create2fa-application.md) | create |  |
| [Get 2FA Applications](actions/get2fa-applications.md) | read |  |

### 2fa Pin

| Action | Operation | Description |
| --- | --- | --- |
| [Send 2FA PIN Code Over SMS](actions/send2fa-pin-code-over-sms.md) | create |  |
| [Verify 2FA PIN](actions/verify2fa-pin.md) | update |  |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read |  |

### Email Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Email Domain](actions/add-email-domain.md) | create |  |
| [Delete Email Domain](actions/delete-email-domain.md) | delete |  |
| [Get Email Domain Details](actions/get-email-domain-details.md) | read |  |
| [Get Email Domains](actions/get-email-domains.md) | read |  |
| [Update Email Domain Tracking Events](actions/update-email-domain-tracking-events.md) | update |  |
| [Verify Email Domain](actions/verify-email-domain.md) | update |  |

### Email Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Message Logs](actions/get-email-message-logs.md) | read |  |
| [Get Outbound Email Delivery Reports](actions/get-outbound-email-delivery-reports.md) | read |  |
| [Send Email Messages](actions/send-email-messages.md) | create |  |
| [Send Fully Featured Email](actions/send-fully-featured-email.md) | create |  |

### Email Suppression

| Action | Operation | Description |
| --- | --- | --- |
| [Add Email Suppressions](actions/add-email-suppressions.md) | create |  |
| [Delete Email Suppressions](actions/delete-email-suppressions.md) | delete |  |
| [Get Email Suppressions](actions/get-email-suppressions.md) | read |  |
| [Get Suppression Domains](actions/get-suppression-domains.md) | read |  |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Template](actions/create-email-template.md) | create |  |
| [Delete Email Template](actions/delete-email-template.md) | delete |  |
| [Generate Email Template Preview](actions/generate-email-template-preview.md) | read |  |
| [Get Email Template](actions/get-email-template.md) | read |  |
| [Get Email Templates](actions/get-email-templates.md) | read |  |
| [Update Email Template](actions/update-email-template.md) | update |  |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Request Email Validations](actions/request-email-validations.md) | create |  |
| [Validate Email Address](actions/validate-email-address.md) | create |  |

### Inbound Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbound SMS Messages](actions/get-inbound-sms-messages.md) | read |  |

### Scheduled Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scheduled Email Statuses](actions/get-scheduled-email-statuses.md) | read |  |
| [Get Scheduled Emails](actions/get-scheduled-emails.md) | read |  |
| [Reschedule Emails](actions/reschedule-emails.md) | update |  |
| [Update Scheduled Email Statuses](actions/update-scheduled-email-statuses.md) | update |  |

### Scheduled Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scheduled SMS Message Status](actions/get-scheduled-sms-message-status.md) | read |  |
| [Get Scheduled SMS Messages](actions/get-scheduled-sms-messages.md) | read |  |
| [Reschedule SMS Messages](actions/reschedule-sms-messages.md) | update |  |
| [Update Scheduled SMS Message Status](actions/update-scheduled-sms-message-status.md) | update |  |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Outbound SMS Delivery Reports](actions/get-outbound-sms-delivery-reports.md) | read |  |
| [Get Outbound SMS Message Logs](actions/get-outbound-sms-message-logs.md) | read |  |
| [Preview SMS Message](actions/preview-sms-message.md) | read |  |
| [Send SMS Message](actions/send-sms-message.md) | create |  |

