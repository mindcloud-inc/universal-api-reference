# <img src="https://images.mindcloud.co/apps/icons/sendcrux_1775167131790.png" alt="Sendcrux logo" width="28" height="28"> Sendcrux: Universal API

Sendcrux is an email marketing and cold outreach platform for managing lists, subscribers, campaigns, delivery events, and related account resources through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendcrux/latest
- **Category:** Marketing
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sendcrux.com
- **Vendor API docs:** https://api.sendbound.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Email Lists](actions/list-email-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/list-email-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Campaigns](actions/list-active-campaigns.md) | read | Retrieves active campaigns from the Sendcrux account. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Sendcrux by UID. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from Sendcrux. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses an existing campaign in Sendcrux. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Add Email List Field](actions/add-email-list-field.md) | create | Creates a custom field for an email list in Sendcrux. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Files](actions/upload-files.md) | create | Uploads one or more files to Sendcrux. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email List](actions/create-email-list.md) | create | Creates a new email list in Sendcrux. |
| [Delete Email List](actions/delete-email-list.md) | delete | Deletes an email list from Sendcrux. |
| [Get Email List](actions/get-email-list.md) | read | Retrieves an email list from Sendcrux by UID. |
| [List Email Lists](actions/list-email-lists.md) | read | Retrieves a list of email lists from Sendcrux. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Send Abuse Notification](actions/send-abuse-notification.md) | create | Creates an abuse notification event in Sendcrux. |
| [Send Bounce Notification](actions/send-bounce-notification.md) | create | Creates a bounce notification event in Sendcrux. |
| [Send Delivery Notification](actions/send-delivery-notification.md) | create | Creates a delivery notification event in Sendcrux. |
| [Send Failed Notification](actions/send-failed-notification.md) | create | Creates a failed notification event in Sendcrux. |
| [Send Notification](actions/send-notification.md) | create | Creates a notification event in Sendcrux. |
| [Send Spam Notification](actions/send-spam-notification.md) | create | Creates a spam notification event in Sendcrux. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Login Token](actions/generate-login-token.md) | create | Creates a login token in Sendcrux. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscribed Subscribers](actions/list-subscribed-subscribers.md) | read | Retrieves subscribed subscribers from a Sendcrux email list. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber Tags](actions/add-subscriber-tags.md) | update | Updates a subscriber in Sendcrux by adding tags. |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in a Sendcrux email list. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from Sendcrux. |
| [Find Subscribers By Email](actions/find-subscribers-by-email.md) | read | Finds subscribers in Sendcrux by email address. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from Sendcrux by UID. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from a Sendcrux email list. |
| [Subscribe Subscriber to List](actions/subscribe-subscriber-to-list.md) | update | Updates a Sendcrux subscriber by subscribing them to a list. |
| [Unsubscribe Subscriber from List](actions/unsubscribe-subscriber-from-list.md) | update | Updates a Sendcrux subscriber by unsubscribing them from a list. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Sendcrux. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [List Subscriptions By Plan](actions/list-subscriptions-by-plan.md) | read |  |

