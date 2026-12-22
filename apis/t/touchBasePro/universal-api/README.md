# <img src="https://images.mindcloud.co/apps/icons/touch-base-pro_1774635799857.png" alt="TouchBasePro logo" width="28" height="28"> TouchBasePro: Universal API

Manage email campaigns, SMS messaging, and email validation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/touchBasePro/latest
- **Category:** Marketing
- **Actions:** 124
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.touchbasepro.com/
- **Vendor API docs:** https://developer.touchbasepro.com/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Validation Credit Balance](actions/get-validation-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-validation-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (124)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from TouchBasePro. |

### Campaign Bounce

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Bounces](actions/list-campaign-bounces.md) | read | Retrieves campaign bounce details from TouchBasePro. |

### Campaign Click

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Clicks](actions/list-campaign-clicks.md) | read | Retrieves campaign click details from TouchBasePro. |

### Campaign Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign From Template](actions/create-campaign-from-template.md) | create | Creates a new campaign from a template in TouchBasePro. |
| [Create Draft Campaign](actions/create-draft-campaign.md) | create | Creates a new draft campaign in TouchBasePro. |

### Campaign Email Client Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Email Client Usage](actions/get-campaign-email-client-usage.md) | read | Retrieves campaign email client usage from TouchBasePro. |

### Campaign Lists And Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Lists And Segments](actions/get-campaign-lists-and-segments.md) | read | Retrieves campaign lists and segments from TouchBasePro. |

### Campaign Open

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Opens](actions/list-campaign-opens.md) | read | Retrieves campaign open details from TouchBasePro. |

### Campaign Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Send Campaign Preview](actions/send-campaign-preview.md) | create | Sends a campaign preview in TouchBasePro. |

### Campaign Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Recipients](actions/list-campaign-recipients.md) | read | Retrieves campaign recipients from TouchBasePro. |

### Campaign Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Unschedule Campaign](actions/unschedule-campaign.md) | update | Unschedules an existing campaign in TouchBasePro. |

### Campaign Send

| Action | Operation | Description |
| --- | --- | --- |
| [Send Draft Campaign](actions/send-draft-campaign.md) | create | Sends a draft campaign in TouchBasePro. |

### Campaign Spam Complaint

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Spam Complaints](actions/list-campaign-spam-complaints.md) | read | Retrieves campaign spam complaints from TouchBasePro. |

### Campaign Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Summary](actions/get-campaign-summary.md) | read | Retrieves a campaign summary from TouchBasePro. |

### Campaign Unsubscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Unsubscribers](actions/list-campaign-unsubscribers.md) | read | Retrieves campaign unsubscribers from TouchBasePro. |

### Classic Email Send

| Action | Operation | Description |
| --- | --- | --- |
| [Send Classic Email](actions/send-classic-email.md) | create | Sends a classic email in TouchBasePro. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves supported country options from TouchBasePro. |

### Draft Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Draft Campaigns](actions/list-draft-campaigns.md) | read | Retrieves draft campaigns from TouchBasePro. |

### Email Client

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Client](actions/get-email-client.md) | read | Retrieves an email client from TouchBasePro. |

### Email Client Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Client Segments](actions/list-email-client-segments.md) | read | Retrieves email client segments from TouchBasePro. |

### Email Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Credit Balance](actions/get-email-credit-balance.md) | read | Retrieves email credit balance from TouchBasePro. |

### Email Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in TouchBasePro. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes an existing custom field from TouchBasePro. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from TouchBasePro. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates an existing custom field in TouchBasePro. |
| [Update Custom Field Options](actions/update-custom-field-options.md) | update | Updates existing custom field options in TouchBasePro. |

### Email List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email List](actions/create-email-list.md) | create | Creates a new email list in TouchBasePro. |
| [Delete Email List](actions/delete-email-list.md) | delete | Deletes an existing email list from TouchBasePro. |
| [Get Email List](actions/get-email-list.md) | read | Retrieves an email list from TouchBasePro. |
| [List Email Lists](actions/list-email-lists.md) | read | Retrieves available email lists from TouchBasePro. |
| [Update Email List](actions/update-email-list.md) | update | Updates an existing email list in TouchBasePro. |

### Email List Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lists For Email](actions/get-lists-for-email.md) | read | Retrieves lists for an email address from TouchBasePro. |

### Email List Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get List Stats](actions/get-list-stats.md) | read | Retrieves statistics for a list from TouchBasePro. |

### Email List Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Subscribers in List](actions/list-active-subscribers-in-list.md) | read | Retrieves active subscribers in a list from TouchBasePro. |
| [List Bounced Subscribers in List](actions/list-bounced-subscribers-in-list.md) | read | Retrieves bounced subscribers in a list from TouchBasePro. |
| [List Deleted Subscribers in List](actions/list-deleted-subscribers-in-list.md) | read | Retrieves deleted subscribers in a list from TouchBasePro. |
| [List Unconfirmed Subscribers in List](actions/list-unconfirmed-subscribers-in-list.md) | read | Retrieves unconfirmed subscribers in a list from TouchBasePro. |
| [List Unsubscribed Subscribers in List](actions/list-unsubscribed-subscribers-in-list.md) | read | Retrieves unsubscribed subscribers in a list from TouchBasePro. |

### Email Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in TouchBasePro. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from TouchBasePro. |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from TouchBasePro. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from TouchBasePro. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in TouchBasePro. |

### Email Segment Rule Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Rule Group To Segment](actions/add-rule-group-to-segment.md) | create | Adds a rule group to a segment in TouchBasePro. |
| [Delete Segment Rules](actions/delete-segment-rules.md) | delete | Deletes existing segment rules from TouchBasePro. |

### Email Segment Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Subscribers in Segment](actions/list-active-subscribers-in-segment.md) | read | Retrieves active subscribers in a segment from TouchBasePro. |

### Email Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Statistics](actions/get-email-statistics.md) | read | Retrieves email statistics details from TouchBasePro. |

### Email Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Subscriber](actions/create-email-subscriber.md) | create | Creates a new email subscriber in TouchBasePro. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from TouchBasePro. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves subscriber details from your TouchBasePro account. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Unsubscribes a subscriber in TouchBasePro. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in TouchBasePro. |

### Email Subscriber History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber History](actions/get-subscriber-history.md) | read | Retrieves subscriber history details from TouchBasePro. |

### Email Subscriber Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Subscribers](actions/import-subscribers.md) | create | Imports subscribers into your TouchBasePro account. |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Template](actions/create-email-template.md) | create | Creates a new email template in TouchBasePro. |
| [Delete Email Template](actions/delete-email-template.md) | delete | Deletes an existing email template from TouchBasePro. |
| [Get Email Template](actions/get-email-template.md) | read | Retrieves an email template from TouchBasePro. |
| [Update Email Template](actions/update-email-template.md) | update | Updates an existing email template in TouchBasePro. |

### Email Template List

| Action | Operation | Description |
| --- | --- | --- |
| [List Client Templates](actions/list-client-templates.md) | read | Retrieves client email templates from TouchBasePro. |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email Address](actions/validate-email-address.md) | read | Validates an email address in TouchBasePro. |

### Email Validation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email List](actions/validate-email-list.md) | create | Validates an email list in TouchBasePro. |

### Email Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Webhook](actions/activate-webhook.md) | update | Activates an existing webhook in TouchBasePro. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in TouchBasePro. |
| [Deactivate Webhook](actions/deactivate-webhook.md) | update | Deactivates an existing webhook in TouchBasePro. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from TouchBasePro. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhooks from TouchBasePro. |
| [Test Webhook](actions/test-webhook.md) | read | Tests an existing webhook in TouchBasePro. |

### Scheduled Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Scheduled Campaigns](actions/list-scheduled-campaigns.md) | read | Retrieves scheduled campaigns from TouchBasePro. |

### Sent Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Sent Campaigns](actions/list-sent-campaigns.md) | read | Retrieves sent campaigns from TouchBasePro. |

### Smart Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Smart Email Details](actions/get-smart-email-details.md) | read | Retrieves smart email details from TouchBasePro. |
| [Get Smart Email List](actions/get-smart-email-list.md) | read | Retrieves a smart email list from TouchBasePro. |

### Smart Email Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Smart Email Groups](actions/list-smart-email-groups.md) | read | Retrieves smart email groups from TouchBasePro. |

### Smart Email Send

| Action | Operation | Description |
| --- | --- | --- |
| [Send Smart Email](actions/send-smart-email.md) | create | Sends a smart email in TouchBasePro. |

### Sms Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Campaign](actions/get-sms-campaign.md) | read | Retrieves an SMS campaign from TouchBasePro. |
| [List SMS Campaigns](actions/list-sms-campaigns.md) | read | Retrieves SMS campaigns from your TouchBasePro account. |

### Sms Campaign Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Campaign Report](actions/get-sms-campaign-report.md) | read | Retrieves an SMS campaign report from TouchBasePro. |

### Sms Campaign Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Campaign Webhook](actions/create-sms-campaign-webhook.md) | create | Creates a new SMS campaign webhook in TouchBasePro. |
| [Delete SMS Campaign Webhook](actions/delete-sms-campaign-webhook.md) | delete | Deletes an existing SMS campaign webhook from TouchBasePro. |
| [Get SMS Campaign Webhook](actions/get-sms-campaign-webhook.md) | read | Retrieves an SMS campaign webhook from TouchBasePro. |
| [List SMS Campaign Webhooks](actions/list-sms-campaign-webhooks.md) | read | Retrieves SMS campaign webhooks from TouchBasePro. |
| [Update SMS Campaign Webhook](actions/update-sms-campaign-webhook.md) | update | Updates an existing SMS campaign webhook in TouchBasePro. |

### Sms Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Credit Balance](actions/get-sms-credit-balance.md) | read | Retrieves SMS credit balance from TouchBasePro. |

### Sms List

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS List](actions/create-sms-list.md) | create | Creates a new SMS list in TouchBasePro. |
| [Delete SMS List](actions/delete-sms-list.md) | delete | Deletes an existing SMS list from TouchBasePro. |
| [Get SMS List](actions/get-sms-list.md) | read | Retrieves an SMS list from TouchBasePro. |
| [List SMS Lists](actions/list-sms-lists.md) | read | Retrieves SMS lists from TouchBasePro. |
| [Update SMS List](actions/update-sms-list.md) | update | Updates an existing SMS list in TouchBasePro. |

### Sms List Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS List Webhook](actions/create-sms-list-webhook.md) | create | Creates a new SMS list webhook in TouchBasePro. |
| [Delete SMS List Webhook](actions/delete-sms-list-webhook.md) | delete | Deletes an existing SMS list webhook from TouchBasePro. |
| [Get SMS List Webhook](actions/get-sms-list-webhook.md) | read | Retrieves an SMS list webhook from TouchBasePro. |
| [List SMS List Webhooks](actions/list-sms-list-webhooks.md) | read | Retrieves SMS list webhooks from TouchBasePro. |
| [Update SMS List Webhook](actions/update-sms-list-webhook.md) | update | Updates an existing SMS list webhook in TouchBasePro. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Message](actions/get-sms-message.md) | read | Retrieves an SMS message from TouchBasePro. |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS in TouchBasePro. |

### Sms Message Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Message Webhook](actions/create-sms-message-webhook.md) | create | Creates a new SMS message webhook in TouchBasePro. |
| [Delete SMS Message Webhook](actions/delete-sms-message-webhook.md) | delete | Deletes an existing SMS message webhook from TouchBasePro. |
| [Get SMS Message Status Webhook](actions/get-sms-message-status-webhook.md) | read | Retrieves an SMS message status webhook from TouchBasePro. |
| [List SMS Message Webhooks](actions/list-sms-message-webhooks.md) | read | Retrieves SMS message webhooks from TouchBasePro. |
| [Update SMS Message Webhook](actions/update-sms-message-webhook.md) | update | Updates an existing SMS message webhook in TouchBasePro. |

### Sms Reply Forward

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Reply Forward](actions/get-sms-reply-forward.md) | read | Retrieves SMS reply forwarding from TouchBasePro. |
| [Set SMS Reply Forward](actions/set-sms-reply-forward.md) | create | Sets SMS reply forwarding in TouchBasePro. |

### Sms Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Subscriber](actions/create-sms-subscriber.md) | create | Creates a new SMS subscriber in TouchBasePro. |
| [Delete SMS Subscriber](actions/delete-sms-subscriber.md) | delete | Deletes an existing SMS subscriber from TouchBasePro. |
| [Get SMS Subscriber](actions/get-sms-subscriber.md) | read | Retrieves an SMS subscriber from TouchBasePro. |
| [List SMS Subscribers](actions/list-sms-subscribers.md) | read | Retrieves SMS subscribers from TouchBasePro. |
| [Update SMS Subscriber](actions/update-sms-subscriber.md) | update | Updates an existing SMS subscriber in TouchBasePro. |

### Sms Subscriber Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import SMS Subscribers](actions/import-sms-subscribers.md) | create | Imports SMS subscribers into TouchBasePro. |

### Suppressed Email Address

| Action | Operation | Description |
| --- | --- | --- |
| [Suppress Email Addresses](actions/suppress-email-addresses.md) | create | Suppresses existing email addresses in TouchBasePro. |
| [Unsuppress Email Address](actions/unsuppress-email-address.md) | update | Unsuppresses an email address in TouchBasePro. |

### Suppression List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Suppression List](actions/get-suppression-list.md) | read | Retrieves the suppression list from TouchBasePro. |

### System Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Time](actions/get-current-time.md) | read | Retrieves current time from TouchBasePro. |

### Time Zone

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves available time zones from TouchBasePro. |

### Transactional Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read | Retrieves a message from TouchBasePro. |
| [Resend Email Message](actions/resend-email-message.md) | create | Resends an email message in TouchBasePro. |

### Transactional Message Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Timeline](actions/get-message-timeline.md) | read | Retrieves message timeline details from TouchBasePro. |

### Validation Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Credit Balance](actions/get-validation-credit-balance.md) | read | Retrieves validation credit balance from TouchBasePro. |

### Validation Job Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation List Status](actions/get-validation-list-status.md) | read | Retrieves validation list status from TouchBasePro. |

### Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Download Validation Result](actions/download-validation-result.md) | read | Downloads a validation result from TouchBasePro. |

### Whatsapp Event

| Action | Operation | Description |
| --- | --- | --- |
| [WhatsApp Track Events](actions/whatsapp-track-events.md) | create | Tracks WhatsApp events in your TouchBasePro account. |

### Whatsapp Media Upload

| Action | Operation | Description |
| --- | --- | --- |
| [WhatsApp Upload Media](actions/whatsapp-upload-media.md) | create | Uploads WhatsApp media files to TouchBasePro. |

### Whatsapp Message

| Action | Operation | Description |
| --- | --- | --- |
| [WhatsApp Send Text Message](actions/whatsapp-send-text-message.md) | create | Sends a WhatsApp text message in TouchBasePro. |

### Whatsapp Template

| Action | Operation | Description |
| --- | --- | --- |
| [WhatsApp Create Template](actions/whatsapp-create-template.md) | create | Creates a new WhatsApp template in TouchBasePro. |

### Whatsapp User

| Action | Operation | Description |
| --- | --- | --- |
| [WhatsApp Get Users](actions/whatsapp-get-users.md) | read | Retrieves WhatsApp user records from TouchBasePro. |

### Whatsapp User Event

| Action | Operation | Description |
| --- | --- | --- |
| [WhatsApp Track User](actions/whatsapp-track-user.md) | create | Tracks a WhatsApp user in TouchBasePro. |

