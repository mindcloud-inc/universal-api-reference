# <img src="https://images.mindcloud.co/apps/icons/unnamed-5_1774454362367.png" alt="Sarbacane logo" width="28" height="28"> Sarbacane: Universal API

Sarbacane is an email, SMS, forms, pages, contacts, and campaign platform. This app integrates Sarbacane's REST APIs for account management, contacts, campaigns, pages, and forms.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sarbacane/latest
- **Category:** Marketing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sarbacane.com/en/
- **Vendor API docs:** https://developers.sarbacane.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in Sarbacane. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from Sarbacane. |
| [Empty List](actions/empty-list.md) | update | Empties an existing list in Sarbacane. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Sarbacane. |

### Audiences

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from your Sarbacane account. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add Campaign Blacklists](actions/add-campaign-blacklists.md) | create | Adds blacklist entries to a campaign in Sarbacane. |
| [Add Campaign Content](actions/add-campaign-content.md) | update | Imports template content into a campaign in Sarbacane. |
| [Cancel Campaign](actions/cancel-campaign.md) | update | Cancels an existing campaign in Sarbacane. |
| [Create Email Campaign](actions/create-email-campaign.md) | create | Creates a new email campaign in Sarbacane. |
| [Create SMS Campaign](actions/create-sms-campaign.md) | create | Creates a new SMS campaign in Sarbacane. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Sarbacane. |
| [Get Campaign Details](actions/get-campaign-details.md) | read | Retrieves campaign details from your Sarbacane account. |
| [Import Campaign List](actions/import-campaign-list.md) | create | Imports a list into a campaign in Sarbacane. |
| [Import Campaign Recipients](actions/import-campaign-recipients.md) | create | Imports recipients into a campaign in Sarbacane. |
| [Import Campaign Template](actions/import-campaign-template.md) | update | Adds content to a campaign send in Sarbacane. |
| [Manage Campaign Teams](actions/manage-campaign-teams.md) | update | Updates campaign teams in your Sarbacane account. |
| [Send Campaign](actions/send-campaign.md) | update | Sends an existing campaign in Sarbacane. |

### Campaign Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Statistics](actions/get-campaign-statistics.md) | read | Retrieves campaign statistics from your Sarbacane account. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from your Sarbacane account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in Sarbacane. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Sarbacane. |
| [Import Contacts](actions/import-contacts.md) | create | Imports contacts into a Sarbacane list. |
| [List Campaign Recipients](actions/list-campaign-recipients.md) | read | Retrieves recipients for a campaign in Sarbacane. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Sarbacane list. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Sarbacane. |
| [Upsert Contact](actions/upsert-contact.md) | update | Finds a contact in Sarbacane, or creates one if needed. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams for List](actions/list-teams-for-list.md) | read | Retrieves groups for a list in Sarbacane. |
| [Update Teams for List](actions/update-teams-for-list.md) | update | Updates groups for a list in Sarbacane. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves account credit details from Sarbacane. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook](actions/add-webhook.md) | create | Creates a new webhook in Sarbacane. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from your Sarbacane account. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your Sarbacane account. |

