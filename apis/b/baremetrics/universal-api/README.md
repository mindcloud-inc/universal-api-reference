# <img src="https://images.mindcloud.co/apps/icons/baremetrics_1774898028027.png" alt="Baremetrics logo" width="28" height="28"> Baremetrics: Universal API

Subscription analytics and Baremetrics operational data, including plans, customers, subscriptions, metrics, and segments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/baremetrics/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://baremetrics.com
- **Vendor API docs:** https://developers.baremetrics.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baremetrics/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in Baremetrics. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes a customer from Baremetrics. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Baremetrics. |
| [Show Customer](actions/show-customer.md) | read | Retrieves a customer from Baremetrics. |
| [Update Customer](actions/update-customer.md) | update | Updates a customer in Baremetrics. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from Baremetrics. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Events](actions/list-customer-events.md) | read | Retrieves customer events from Baremetrics. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Show Customers](actions/show-customers.md) | read | Retrieves customers for a metric from Baremetrics. |
| [Show Metric](actions/show-metric.md) | read | Retrieves a metric from Baremetrics. |
| [Show Plan Breakout](actions/show-plan-breakout.md) | read | Retrieves metric breakdowns by plan from Baremetrics. |
| [Show Summary](actions/show-summary.md) | read | Retrieves summary metrics from Baremetrics. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a segment in Baremetrics. |
| [List Fields](actions/list-fields.md) | read | Retrieves segment fields from Baremetrics. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from Baremetrics. |
| [Search Segment](actions/search-segment.md) | read | Finds segment results in Baremetrics without saving the segment. |
| [Show Segment](actions/show-segment.md) | read | Retrieves a segment from Baremetrics. |
| [Update Segment](actions/update-segment.md) | update | Updates a segment in Baremetrics. |

### Service Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Baremetrics. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create | Creates a plan in Baremetrics. |
| [Delete Plan](actions/delete-plan.md) | delete | Deletes a plan from Baremetrics. |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from Baremetrics. |
| [Show Plan](actions/show-plan.md) | read | Retrieves a plan from Baremetrics. |
| [Update Plan](actions/update-plan.md) | update | Updates a plan in Baremetrics. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels a subscription in Baremetrics. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in Baremetrics. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes a subscription from Baremetrics. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Baremetrics. |
| [Show Subscription](actions/show-subscription.md) | read | Retrieves a subscription from Baremetrics. |
| [Update Subscription](actions/update-subscription.md) | update | Updates a subscription in Baremetrics. |

