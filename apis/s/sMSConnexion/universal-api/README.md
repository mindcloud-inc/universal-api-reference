# <img src="https://images.mindcloud.co/apps/icons/author-sms-connexion_1775243158143.png" alt="SMS Connexion logo" width="28" height="28"> SMS Connexion: Universal API

Send SMS, manage campaigns, and track messaging delivery across channels

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSConnexion/latest
- **Category:** Support / Contact Center
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sms.cx/
- **Vendor API docs:** https://sms.cx/sms-api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Optouts](actions/add-contact-to-optouts.md) | create | Adds contacts to the optout list in SMS Connexion. |
| [Cancel OTP](actions/cancel-otp.md) | delete | Deletes an existing OTP from SMS Connexion. |
| [Create OTP](actions/create-otp.md) | create | Creates a new OTP in SMS Connexion. |
| [Estimate SMS](actions/estimate-sms.md) | read | Estimates a new SMS in SMS Connexion. |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves the current account balance from SMS Connexion. |
| [Get Advanced Report](actions/get-advanced-report.md) | read | Retrieves an advanced report from SMS Connexion. |
| [Get Bulk Number Lookup CSV Export](actions/get-bulk-number-lookup-csv-export.md) | read | Retrieves a bulk lookup export from SMS Connexion as CSV. |
| [Get Bulk Number Lookup Status](actions/get-bulk-number-lookup-status.md) | read | Retrieves a bulk number lookup result from SMS Connexion. |
| [Get Bulk Number Lookup XLSX Export](actions/get-bulk-number-lookup-xlsx-export.md) | read | Retrieves a bulk lookup export from SMS Connexion as XLSX. |
| [Get Campaign Report](actions/get-campaign-report.md) | read | Retrieves a campaign report from SMS Connexion. |
| [Get Campaign Report CSV Export](actions/get-campaign-report-csv-export.md) | read | Retrieves a campaign report export from SMS Connexion as CSV. |
| [Get Campaign Report XLSX Export](actions/get-campaign-report-xlsx-export.md) | read | Retrieves a campaign report export from SMS Connexion as XLSX. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from SMS Connexion. |
| [Get Conversation Read Status](actions/get-conversation-read-status.md) | read |  |
| [Get Number Lookup Status](actions/get-number-lookup-status.md) | read | Retrieves a number lookup result from SMS Connexion. |
| [Get OTP Status](actions/get-otp-status.md) | read | Retrieves an OTP status from SMS Connexion. |
| [Get Report CSV Export](actions/get-report-csv-export.md) | read | Retrieves an advanced report export from SMS Connexion as CSV. |
| [Get Report Message](actions/get-report-message.md) | read | Retrieves a single message report from SMS Connexion. |
| [Get Report Summary](actions/get-report-summary.md) | read | Retrieves summary reports by dimension from SMS Connexion. |
| [Get Report XLSX Export](actions/get-report-xlsx-export.md) | read | Retrieves an advanced report export from SMS Connexion as XLSX. |
| [List Bulk Lookup Campaigns](actions/list-bulk-lookup-campaigns.md) | read | Retrieves bulk lookup campaigns from SMS Connexion. |
| [List Campaign Reports](actions/list-campaign-reports.md) | read | Retrieves sent campaigns from SMS Connexion. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from SMS Connexion. |
| [List Groups](actions/list-groups.md) | read | Retrieves contact groups from SMS Connexion. |
| [List Optouts](actions/list-optouts.md) | read | Retrieves opted-out contacts from SMS Connexion. |
| [List Originators](actions/list-originators.md) | read | Retrieves available originators from SMS Connexion. |
| [List Templates](actions/list-templates.md) | read | Retrieves message templates from SMS Connexion. |
| [Lookup Numbers In Bulk](actions/lookup-numbers-in-bulk.md) | create | Creates a bulk number lookup in SMS Connexion. |
| [Lookup Single Number](actions/lookup-single-number.md) | read | Looks up a phone number in SMS Connexion. |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message with SMS Connexion. |
| [Send SMS In Conversation](actions/send-sms-in-conversation.md) | create | Sends an SMS reply in SMS Connexion. |
| [Send Viber In Conversation](actions/send-viber-in-conversation.md) | create | Sends a Viber reply in SMS Connexion. |
| [Send WhatsApp In Conversation](actions/send-whatsapp-in-conversation.md) | create | Sends a WhatsApp reply in SMS Connexion. |
| [Validate Number](actions/validate-number.md) | read | Validates a phone number in SMS Connexion. |
| [Verify OTP](actions/verify-otp.md) | update | Verifies an OTP in SMS Connexion. |

