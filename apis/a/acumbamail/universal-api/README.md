# <img src="https://images.mindcloud.co/apps/icons/acumbamail_1775238070331.png" alt="Acumbamail logo" width="28" height="28"> Acumbamail: Universal API

Acumbamail: Manage email campaigns, subscribers, SMS, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/acumbamail/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://acumbamail.com
- **Vendor API docs:** https://acumbamail.com/apidoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumbamail/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates and sends a campaign in Acumbamail. |
| [Get Campaign Basic Information](actions/get-campaign-basic-information.md) | read | Retrieves basic campaign information from Acumbamail. |
| [Get Campaign Total Information](actions/get-campaign-total-information.md) | read | Retrieves complete campaign information from Acumbamail. |
| [List Campaign Clicks](actions/list-campaign-clicks.md) | read | Retrieves campaign click activity from Acumbamail. |
| [List Campaign Links](actions/list-campaign-links.md) | read | Retrieves campaign links and clicks from Acumbamail. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves created campaign names and IDs from Acumbamail. |
| [Send Template Campaign](actions/send-template-campaign.md) | create | Creates and sends a template campaign in Acumbamail. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves forms for a subscriber list in Acumbamail. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Configure List Webhook](actions/configure-list-webhook.md) | update | Updates list webhook settings in Acumbamail. |
| [Get List Webhook](actions/get-list-webhook.md) | read | Retrieves list webhook settings from Acumbamail. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a subscriber list in Acumbamail. |
| [Get List Stats](actions/get-list-stats.md) | read | Retrieves subscriber list statistics from Acumbamail. |
| [List List Segments](actions/list-list-segments.md) | read | Retrieves subscriber list segments from Acumbamail. |
| [List Lists](actions/list-lists.md) | read | Retrieves available subscriber lists from Acumbamail. |

### Sms

| Action | Operation | Description |
| --- | --- | --- |
| [List SMS Campaigns](actions/list-sms-campaigns.md) | read | Retrieves SMS campaign summaries from Acumbamail. |
| [Send SMS](actions/send-sms.md) | create | Sends one or more SMS messages from Acumbamail. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber](actions/add-subscriber.md) | create | Creates a subscriber in an Acumbamail list. |
| [Batch Add Subscribers](actions/batch-add-subscribers.md) | create | Creates subscribers in an Acumbamail list in bulk. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes a subscriber from an Acumbamail list. |
| [Get Subscriber Details](actions/get-subscriber-details.md) | read | Retrieves detailed subscriber information from Acumbamail. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from an Acumbamail list. |
| [Search Subscriber](actions/search-subscriber.md) | read | Finds a subscriber across Acumbamail lists by email. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Updates a subscriber to unsubscribe from an Acumbamail list. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves campaign templates and availability from Acumbamail. |

