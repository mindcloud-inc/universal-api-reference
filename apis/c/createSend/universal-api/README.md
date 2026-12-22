# <img src="https://images.mindcloud.co/apps/icons/44748_1774628733846.png" alt="CreateSend logo" width="28" height="28"> CreateSend: Universal API

Email marketing platform for managing clients, subscriber lists, segments, campaigns, templates, and reports through the Campaign Monitor CreateSend API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/createSend/latest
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
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/createSend/actions/list-clients/run" \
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
| [Create Draft Campaign](actions/create-draft-campaign.md) | create | Creates a draft campaign in CreateSend. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from CreateSend. |
| [Get Campaign Summary](actions/get-campaign-summary.md) | read | Retrieves a campaign summary from CreateSend. |
| [Send Draft Campaign](actions/send-draft-campaign.md) | update | Sends a draft campaign in CreateSend. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Draft Campaigns](actions/list-draft-campaigns.md) | read | Retrieves draft campaigns for a client in CreateSend. |
| [List Scheduled Campaigns](actions/list-scheduled-campaigns.md) | read | Retrieves scheduled campaigns for a client in CreateSend. |
| [List Sent Campaigns](actions/list-sent-campaigns.md) | read | Retrieves sent campaigns for a client in CreateSend. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Details](actions/get-client-details.md) | read | Retrieves client details from CreateSend. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from CreateSend. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in CreateSend. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from CreateSend. |
| [Get List Details](actions/get-list-details.md) | read | Retrieves list details from CreateSend. |
| [Get List Stats](actions/get-list-stats.md) | read | Retrieves list stats from CreateSend. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields for a list in CreateSend. |
| [Update List](actions/update-list.md) | update | Updates an existing list in CreateSend. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriber Lists](actions/list-subscriber-lists.md) | read | Retrieves subscriber lists for a client in CreateSend. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in CreateSend. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from CreateSend. |
| [Get Segment Details](actions/get-segment-details.md) | read | Retrieves segment details from CreateSend. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in CreateSend. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves segments for a client in CreateSend. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber](actions/add-subscriber.md) | create | Creates a new subscriber in CreateSend. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from CreateSend by email address. |
| [Get Subscriber Details](actions/get-subscriber-details.md) | read | Retrieves subscriber details from CreateSend by email address. |
| [Get Subscriber History](actions/get-subscriber-history.md) | read | Retrieves subscriber history from CreateSend by email address. |
| [List Active Subscribers](actions/list-active-subscribers.md) | read | Retrieves active subscribers for a list in CreateSend. |
| [List Bounced Subscribers](actions/list-bounced-subscribers.md) | read | Retrieves bounced subscribers for a list in CreateSend. |
| [List Deleted Subscribers](actions/list-deleted-subscribers.md) | read | Retrieves deleted subscribers for a list in CreateSend. |
| [List Unconfirmed Subscribers](actions/list-unconfirmed-subscribers.md) | read | Retrieves unconfirmed subscribers for a list in CreateSend. |
| [List Unsubscribed Subscribers](actions/list-unsubscribed-subscribers.md) | read | Retrieves unsubscribed subscribers for a list in CreateSend. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in CreateSend by email address. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates for a client in CreateSend. |

