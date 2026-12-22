# <img src="https://images.mindcloud.co/apps/icons/super-send_1775142399349.png" alt="SuperSend logo" width="28" height="28"> SuperSend: Universal API

Manage contacts, campaigns, conversations, and deliverability in SuperSend

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/superSend/latest
- **Category:** Marketing
- **Actions:** 57
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.supersend.io
- **Vendor API docs:** https://docs.supersend.io/docs/v2-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (57)

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [List Announcements](actions/list-announcements.md) | read | Retrieves announcements from SuperSend. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in SuperSend. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from SuperSend. |
| [Get Campaign Sequence](actions/get-campaign-sequence.md) | read | Retrieves a campaign sequence from SuperSend. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from SuperSend. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in SuperSend. |
| [Update Campaign Sequence](actions/update-campaign-sequence.md) | update | Updates a campaign sequence in SuperSend. |

### Capacity Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capacity Summary](actions/get-capacity-summary.md) | read | Retrieves the capacity summary from SuperSend. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign Category](actions/create-campaign-category.md) | create | Creates a new campaign category in SuperSend. |
| [Delete Campaign Category](actions/delete-campaign-category.md) | delete | Deletes an existing campaign category from SuperSend. |
| [List Campaign Categories](actions/list-campaign-categories.md) | read | Retrieves campaign categories from SuperSend. |
| [Update Campaign Category](actions/update-campaign-category.md) | update | Updates an existing campaign category in SuperSend. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Label to Contact Profile](actions/assign-label-to-contact-profile.md) | create | Assigns a profile label to a SuperSend contact. |
| [Bulk Import Contacts](actions/bulk-import-contacts.md) | create | Creates multiple contacts in SuperSend. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in SuperSend. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from SuperSend. |
| [Delete Contact by Identifier](actions/delete-contact-by-identifier.md) | delete | Deletes contacts from SuperSend by identifier. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from SuperSend. |
| [List Contact Profile Labels](actions/list-contact-profile-labels.md) | read | Retrieves profile labels for a SuperSend contact. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from SuperSend. |
| [Remove Contact Profile Label](actions/remove-contact-profile-label.md) | delete | Deletes a profile label from a SuperSend contact. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in SuperSend. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from SuperSend. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from SuperSend. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in SuperSend. |

### Deliverability Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deliverability Summary](actions/get-deliverability-summary.md) | read | Retrieves the deliverability summary from SuperSend. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from SuperSend. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from SuperSend. |
| [Purchase Domains](actions/purchase-domains.md) | create | Creates managed domains in SuperSend. |
| [Purchase Domains and Mailboxes](actions/purchase-domains-and-mailboxes.md) | create | Creates managed domains and mailboxes in SuperSend. |

### Domain Health Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Health Summary](actions/get-domain-health-summary.md) | read | Retrieves the domain health summary from SuperSend. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email (SMTP)](actions/verify-email-smtp.md) | create | Verifies an email in SuperSend using SMTP. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from SuperSend. |
| [List Events](actions/list-events.md) | read | Retrieves events from SuperSend. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get Health Check](actions/get-health-check.md) | read | Retrieves the SuperSend service health status. |

### Mailbox

| Action | Operation | Description |
| --- | --- | --- |
| [Purchase Mailboxes](actions/purchase-mailboxes.md) | create | Creates managed mailboxes in SuperSend. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation Messages](actions/get-conversation-messages.md) | read | Retrieves messages from a SuperSend conversation. |
| [Send Conversation Message](actions/send-conversation-message.md) | create | Creates a message in a SuperSend conversation. |

### Outbound Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Outbound Summary](actions/get-outbound-summary.md) | read | Retrieves the outbound summary from SuperSend. |

### Placement Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Placement Test](actions/create-placement-test.md) | create | Creates a new placement test in SuperSend. |
| [Export Placement Tests](actions/export-placement-tests.md) | create | Creates a placement test export in SuperSend. |
| [Get Placement Test](actions/get-placement-test.md) | read | Retrieves a placement test from SuperSend. |
| [List Placement Tests](actions/list-placement-tests.md) | read | Retrieves placement tests from SuperSend. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sender](actions/get-sender.md) | read | Retrieves a sender from SuperSend. |
| [List Senders](actions/list-senders.md) | read | Retrieves senders from SuperSend. |
| [Update Sender](actions/update-sender.md) | update | Updates an existing sender in SuperSend. |

### Sender Health Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sender Health Summary](actions/get-sender-health-summary.md) | read | Retrieves the sender health summary from SuperSend. |

### Team Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Cost Allocation](actions/get-team-cost-allocation.md) | read | Retrieves team cost allocation from SuperSend. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in SuperSend. |
| [Get Team](actions/get-team.md) | read | Retrieves a team from SuperSend. |
| [Get Team Usage](actions/get-team-usage.md) | read | Retrieves team usage from SuperSend. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from SuperSend. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in SuperSend. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from SuperSend. |

### Webhook Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Delivery](actions/get-webhook-delivery.md) | read | Retrieves a webhook delivery from SuperSend. |
| [List Webhook Deliveries](actions/list-webhook-deliveries.md) | read | Retrieves webhook deliveries from SuperSend. |
| [Retry Webhook Delivery](actions/retry-webhook-delivery.md) | create | Retries a webhook delivery in SuperSend. |

