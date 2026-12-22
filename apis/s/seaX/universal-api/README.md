# <img src="https://images.mindcloud.co/apps/icons/sea-x_1776106378520.png" alt="SeaX logo" width="28" height="28"> SeaX: Universal API

SeaX by SeaSalt.ai provides workspace-scoped messaging, conversation, contact, campaign, phone, voice, and WhatsApp management APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/seaX/latest
- **Category:** Communication / Team Messaging
- **Actions:** 85
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seax.seasalt.ai
- **Vendor API docs:** https://api.seasalt.ai/seax/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List API Keys](actions/list-api-keys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaX/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (85)

### Ai Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Agents](actions/list-ai-agents.md) | read | Retrieves AI agents from the current SeaX workspace. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates an API key in the current SeaX workspace. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an API key from the current SeaX workspace. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from the current SeaX workspace. |
| [Reset API Keys](actions/reset-api-keys.md) | create | Resets SeaX API keys and creates a replacement. |
| [Update API Key](actions/update-api-key.md) | update | Updates an API key in the current SeaX workspace. |

### Auto Dialer Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Auto Dialer Campaign](actions/create-auto-dialer-campaign.md) | create | Creates an auto dialer campaign in SeaX. |
| [Delete Auto Dialer Campaign](actions/delete-auto-dialer-campaign.md) | delete | Deletes an auto dialer campaign from SeaX. |
| [Get Auto Dialer Campaign](actions/get-auto-dialer-campaign.md) | read | Retrieves an auto dialer campaign from SeaX. |
| [List Auto Dialer Campaigns](actions/list-auto-dialer-campaigns.md) | read | Retrieves auto dialer campaigns from SeaX. |
| [Update Auto Dialer Campaign](actions/update-auto-dialer-campaign.md) | update | Updates an auto dialer campaign in SeaX. |

### Auto Dialer Campaign Contact Template

| Action | Operation | Description |
| --- | --- | --- |
| [Download Auto Dialer Campaign Contact Template](actions/download-auto-dialer-campaign-contact-template.md) | read | Retrieves a contact template for a SeaX auto dialer campaign. |

### Auto Dialer Campaign Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Auto Dialer Campaign Jobs](actions/list-auto-dialer-campaign-jobs.md) | read | Retrieves jobs for a SeaX auto dialer campaign. |

### Auto Dialer Campaign Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Auto Dialer Campaign Logs](actions/list-auto-dialer-campaign-logs.md) | read | Retrieves logs for a SeaX auto dialer campaign. |

### Auto Dialer Campaign Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Download Auto Dialer Campaign Logs](actions/download-auto-dialer-campaign-logs.md) | read | Retrieves a log download for a SeaX auto dialer campaign. |

### Auto Dialer Campaign Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auto Dialer Campaign Results](actions/get-auto-dialer-campaign-results.md) | read | Retrieves structured results for a SeaX auto dialer campaign. |

### Auto Dialer Campaign Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Auto Dialer Campaign Webhook](actions/create-auto-dialer-campaign-webhook.md) | create | Creates a webhook for a SeaX auto dialer campaign. |

### Auto Dialer Contact Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Auto Dialer Campaign Contact File](actions/validate-auto-dialer-campaign-contact-file.md) | create | Validates a contact file for a SeaX auto dialer campaign. |

### Auto Dialer Dry Run

| Action | Operation | Description |
| --- | --- | --- |
| [Dry Run Auto Dialer Campaign](actions/dry-run-auto-dialer-campaign.md) | create | Retrieves a dry run preview for a SeaX auto dialer campaign. |

### Auto Dialer Execution Callback

| Action | Operation | Description |
| --- | --- | --- |
| [Callback Auto Dialer Campaign Execution](actions/callback-auto-dialer-campaign-execution.md) | create |  |

### Auto Dialer Gather Callback

| Action | Operation | Description |
| --- | --- | --- |
| [Callback Auto Dialer Campaign Gather](actions/callback-auto-dialer-campaign-gather.md) | create |  |

### Auto Dialer Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Auto Dialer Campaign](actions/validate-auto-dialer-campaign.md) | create | Validates a SeaX auto dialer campaign. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a campaign in the current SeaX workspace. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes a campaign from the current SeaX workspace. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from the current SeaX workspace. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from the current SeaX workspace. |
| [Update Campaign](actions/update-campaign.md) | update | Updates a campaign in the current SeaX workspace. |

### Campaign Contact Template

| Action | Operation | Description |
| --- | --- | --- |
| [Download Campaign Contact Template](actions/download-campaign-contact-template.md) | read | Retrieves a contact template for a SeaX campaign. |

### Campaign Contact Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Campaign Contact File](actions/validate-campaign-contact-file.md) | create | Validates a contact file for a SeaX campaign. |

### Campaign Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Logs](actions/list-campaign-logs.md) | read | Retrieves logs for a SeaX campaign. |

### Campaign Log Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Campaign Logs](actions/download-campaign-logs.md) | read | Retrieves a log download for a SeaX campaign. |

### Campaign Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign Webhook](actions/create-campaign-webhook.md) | create | Creates a webhook for a SeaX campaign. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in the current SeaX workspace. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from the current SeaX workspace. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from the current SeaX workspace. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in the current SeaX workspace. |

### Contact Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Contacts](actions/import-contacts.md) | create | Imports contacts into SeaX from a CSV file. |

### Contact Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Label](actions/create-contact-label.md) | create | Creates a contact label in the current SeaX workspace. |
| [Delete Contact Label](actions/delete-contact-label.md) | delete | Deletes a contact label from the current SeaX workspace. |
| [List Contact Labels](actions/list-contact-labels.md) | read | Retrieves contact labels from the current SeaX workspace. |
| [Update Contact Label](actions/update-contact-label.md) | update | Updates a contact label in the current SeaX workspace. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from the current SeaX workspace. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from the current SeaX workspace. |
| [Update Conversation](actions/update-conversation.md) | update | Updates a conversation in the current SeaX workspace. |

### General Call Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create General Call Campaign](actions/create-general-call-campaign.md) | create | Creates a general call campaign in SeaX. |

### General Sms Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create General SMS Campaign](actions/create-general-sms-campaign.md) | create | Creates a general SMS campaign in SeaX. |

### General Wabp Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create General WABP Campaign](actions/create-general-wabp-campaign.md) | create | Creates a general WhatsApp campaign in SeaX. |

### Highly Structured Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Highly Structured Message](actions/send-highly-structured-message.md) | create | Sends a structured WhatsApp message from SeaX. |

### Highly Structured Message Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Highly Structured Message Campaign](actions/create-highly-structured-message-campaign.md) | create | Creates a WhatsApp template campaign in SeaX. |

### Instagram Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Instagram Integration](actions/delete-instagram-integration.md) | delete | Deletes an Instagram integration from SeaX by phone. |
| [Get Instagram Integration](actions/get-instagram-integration.md) | read | Retrieves Instagram integration settings from SeaX by phone. |
| [Upsert Instagram Integration](actions/upsert-instagram-integration.md) | update | Updates Instagram integration settings in SeaX. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves a job from the current SeaX workspace. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from the current SeaX workspace. |

### Line Official Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Delete LINE Official Integration](actions/delete-line-official-integration.md) | delete | Deletes a LINE Official integration from SeaX by phone. |
| [Get LINE Official Integration](actions/get-line-official-integration.md) | read | Retrieves LINE Official integration settings from SeaX by phone. |
| [Upsert LINE Official Integration](actions/upsert-line-official-integration.md) | update | Updates LINE Official integration settings in SeaX. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Messages](actions/list-conversation-messages.md) | read | Retrieves messages for a SeaX conversation. |
| [List Messages](actions/list-messages.md) | read | Finds messages in SeaX by filter criteria. |
| [Send Message](actions/send-message.md) | create | Sends an SMS or MMS message from SeaX. |
| [Send WABP Template Message](actions/send-wabp-template-message.md) | create | Sends a WhatsApp template message from SeaX. |

### Messaging Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Messaging Service](actions/get-messaging-service.md) | read | Retrieves a messaging service from SeaX. |
| [List Messaging Services](actions/list-messaging-services.md) | read | Retrieves messaging services from the current SeaX workspace. |

### Messenger Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Messenger Integration](actions/delete-messenger-integration.md) | delete | Deletes a Messenger integration from SeaX by phone. |
| [Get Messenger Integration](actions/get-messenger-integration.md) | read | Retrieves Messenger integration settings from SeaX by phone. |
| [Upsert Messenger Integration](actions/upsert-messenger-integration.md) | update | Updates Messenger integration settings in SeaX. |

### Phone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phone](actions/create-phone.md) | create | Creates a phone number in the current SeaX workspace. |
| [Delete Phone](actions/delete-phone.md) | delete | Deletes a phone number from the current SeaX workspace. |
| [List Phones](actions/list-phones.md) | read | Retrieves phone numbers from the current SeaX workspace. |
| [Update Phone](actions/update-phone.md) | update | Updates a phone number in the current SeaX workspace. |

### Phone Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query Phone](actions/query-phone.md) | create |  |

### Phone Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Unset Phone Recipient](actions/unset-phone-recipient.md) | update | Updates a SeaX phone by clearing its recipient. |

### Phone Revision

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Revisions](actions/list-phone-revisions.md) | read | Retrieves revisions for a SeaX phone number. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS Message](actions/send-sms-message.md) | create | Sends a direct SMS message from SeaX. |

### User Activity Log

| Action | Operation | Description |
| --- | --- | --- |
| [List User Activity Logs](actions/list-user-activity-logs.md) | read | Retrieves user activity logs from the current SeaX workspace. |

### Verified Caller

| Action | Operation | Description |
| --- | --- | --- |
| [Unset Verified Caller](actions/unset-verified-caller.md) | update | Updates a SeaX phone by unsetting its verified caller. |

### Voice Call Session

| Action | Operation | Description |
| --- | --- | --- |
| [List Voice Call Sessions](actions/list-voice-call-sessions.md) | read | Retrieves voice call sessions from SeaX. |
| [Refresh Voice Call Session](actions/refresh-voice-call-session.md) | update | Updates voice call session statistics in SeaX. |

### Whatsapp Business Platform Account

| Action | Operation | Description |
| --- | --- | --- |
| [Delete WhatsApp Business Platform Account](actions/delete-whatsapp-business-platform-account.md) | delete | Deletes a WhatsApp Business Platform account from SeaX. |
| [List WhatsApp Business Platform Accounts](actions/list-whatsapp-business-platform-accounts.md) | read | Retrieves WhatsApp Business Platform accounts from SeaX. |
| [Resync WhatsApp Business Platform Account](actions/resync-whatsapp-business-platform-account.md) | update | Updates a SeaX WhatsApp Business Platform account by resyncing it. |
| [Sync WhatsApp Business Platform By Code](actions/sync-whatsapp-business-platform-by-code.md) | create | Adds a WhatsApp Business Platform account to SeaX by code. |

### Whatsapp Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send WABP Message](actions/send-wabp-message.md) | create | Sends a direct WhatsApp message from SeaX. |

### Whatsapp Template

| Action | Operation | Description |
| --- | --- | --- |
| [List WhatsApp Business Platform Highly Structured Templates](actions/list-whatsapp-business-platform-highly-structured-templates.md) | read | Retrieves WhatsApp template options from SeaX by phone number. |
| [List WhatsApp Business Platform Templates](actions/list-whatsapp-business-platform-templates.md) | read | Retrieves WhatsApp Business Platform templates from SeaX. |

