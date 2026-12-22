# <img src="https://images.mindcloud.co/apps/icons/favicon_1773066174767.png" alt="Customer.io logo" width="28" height="28"> Customer.io: Universal API

Create journeys, send messages, sync data, and analyze campaign performance.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/customerio/latest
- **Category:** Marketing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://customer.io
- **Vendor API docs:** https://docs.customer.io/integrations/api/app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broadcast](actions/get-broadcast.md) | read | Retrieves a broadcast from Customer.io. |
| [List Broadcasts](actions/list-broadcasts.md) | read | Retrieves broadcasts from Customer.io. |

### Broadcast Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broadcast Metrics](actions/get-broadcast-metrics.md) | read | Retrieves metrics for a Customer.io broadcast. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Customer.io. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Customer.io. |

### Campaign Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Metrics](actions/get-campaign-metrics.md) | read | Retrieves metrics for a Customer.io campaign. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Attributes](actions/list-customer-attributes.md) | read | Retrieves attributes for a customer in Customer.io. |
| [List Customer Messages](actions/list-customer-messages.md) | read | Retrieves messages sent to a customer in Customer.io. |
| [List Customer Segments](actions/list-customer-segments.md) | read | Retrieves segments for a customer in Customer.io. |
| [List Customer Subscription Preferences](actions/list-customer-subscription-preferences.md) | read | Retrieves subscription preferences for a customer in Customer.io. |
| [List Customers, Attributes, and Devices](actions/list-customers-attributes-and-devices.md) | read | Retrieves customers, attributes, and devices from Customer.io by ID. |
| [List Customers by Email](actions/list-customers-by-email.md) | read | Finds customers in Customer.io by email address. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in Customer.io by filter. |

### Customer Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Activities](actions/list-customer-activities.md) | read | Retrieves activities for a customer in Customer.io. |

### Newsletter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Newsletter](actions/get-newsletter.md) | read | Retrieves a newsletter from Customer.io. |
| [List Newsletters](actions/list-newsletters.md) | read | Retrieves newsletters from Customer.io. |

### Newsletter Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Newsletter Metrics](actions/get-newsletter-metrics.md) | read | Retrieves metrics for a Customer.io newsletter. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from Customer.io. |
| [Get Segment Customer Count](actions/get-segment-customer-count.md) | read | Retrieves the customer count for a Customer.io segment. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from Customer.io. |

### Segment Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers in a Segment](actions/list-customers-in-segment.md) | read | Retrieves customers in a segment from Customer.io. |

### Subscription Topic

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Topics](actions/list-subscription-topics.md) | read | Retrieves subscription topics from Customer.io. |

### Transactional Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Email](actions/send-transactional-email.md) | create | Sends a transactional email from Customer.io. |

### Transactional Inbox Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Inbox Message](actions/send-transactional-inbox-message.md) | create | Sends a transactional inbox message from Customer.io. |

### Transactional Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transactional Message](actions/get-transactional-message.md) | read | Retrieves a transactional message from Customer.io. |
| [List Transactional Messages](actions/list-transactional-messages.md) | read | Retrieves transactional messages from Customer.io. |

### Transactional Message Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transactional Message Deliveries](actions/get-transactional-message-deliveries.md) | read | Retrieves deliveries for a Customer.io transactional message. |

### Transactional Message Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transactional Message Metrics](actions/get-transactional-message-metrics.md) | read | Retrieves metrics for a Customer.io transactional message. |

### Transactional Push

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Push](actions/send-transactional-push.md) | create | Sends a transactional push message from Customer.io. |

### Transactional Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional SMS](actions/send-transactional-sms.md) | create | Sends a transactional SMS from Customer.io. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Customer.io. |

