# <img src="https://images.mindcloud.co/apps/icons/campaign-monitor_1773163893926.png" alt="Campaign Monitor logo" width="28" height="28"> Campaign Monitor: Universal API

Email marketing platform for managing clients, lists, subscribers, campaigns, segments, templates, and reporting through the Campaign Monitor API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/campaignMonitor/latest
- **Category:** Marketing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.campaignmonitor.com/
- **Vendor API docs:** https://www.campaignmonitor.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Campaign](actions/create-draft-campaign.md) | create | Creates a draft campaign in Campaign Monitor. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Campaign Monitor. |
| [Get Campaign Summary](actions/get-campaign-summary.md) | read | Retrieves summary metrics for a sent Campaign Monitor campaign. |
| [Send Draft Campaign](actions/send-draft-campaign.md) | update | Sends a draft campaign in Campaign Monitor. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Draft Campaigns](actions/list-draft-campaigns.md) | read | Retrieves draft campaigns for a Campaign Monitor client. |
| [List Scheduled Campaigns](actions/list-scheduled-campaigns.md) | read | Retrieves scheduled campaigns for a Campaign Monitor client. |
| [List Sent Campaigns](actions/list-sent-campaigns.md) | read | Retrieves sent campaigns for a Campaign Monitor client. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves clients in the authenticated Campaign Monitor account. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Details](actions/get-client-details.md) | read | Retrieves details for a Campaign Monitor client. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in Campaign Monitor. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from Campaign Monitor. |
| [Get List Details](actions/get-list-details.md) | read | Retrieves details for a Campaign Monitor list. |
| [Get List Stats](actions/get-list-stats.md) | read | Retrieves statistics for a Campaign Monitor list. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields for a Campaign Monitor list. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Campaign Monitor. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriber Lists](actions/list-subscriber-lists.md) | read | Retrieves subscriber lists for a Campaign Monitor client. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in Campaign Monitor. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from Campaign Monitor. |
| [Get Segment Details](actions/get-segment-details.md) | read | Retrieves details for a Campaign Monitor segment. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in Campaign Monitor. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves segments for a Campaign Monitor client. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber](actions/add-subscriber.md) | create | Adds a subscriber to a Campaign Monitor list, or updates an existing one. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes a subscriber from a Campaign Monitor list by email address. |
| [Get Subscriber Details](actions/get-subscriber-details.md) | read | Retrieves a Campaign Monitor subscriber by email address. |
| [List Active Subscribers](actions/list-active-subscribers.md) | read | Retrieves active subscribers from a Campaign Monitor list. |
| [List Bounced Subscribers](actions/list-bounced-subscribers.md) | read | Retrieves bounced subscribers from a Campaign Monitor list. |
| [List Deleted Subscribers](actions/list-deleted-subscribers.md) | read | Retrieves deleted subscribers from a Campaign Monitor list. |
| [List Subscriber History](actions/list-subscriber-history.md) | read | Retrieves history for a Campaign Monitor subscriber by email address. |
| [List Unconfirmed Subscribers](actions/list-unconfirmed-subscribers.md) | read | Retrieves unconfirmed subscribers from a Campaign Monitor list. |
| [List Unsubscribed Subscribers](actions/list-unsubscribed-subscribers.md) | read | Retrieves unsubscribed subscribers from a Campaign Monitor list. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in a Campaign Monitor list. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates for a Campaign Monitor client. |

