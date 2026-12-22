# <img src="https://images.mindcloud.co/apps/icons/idw-m-7fu-gl-1774634976465_1774634982448.png" alt="ProfitWell logo" width="28" height="28"> ProfitWell: Universal API

Track subscription metrics, customers, plans, and retention performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/profitWell/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.paddle.com/profitwell-metrics
- **Vendor API docs:** https://classic.paddle.com/profitwell/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Settings](actions/get-company-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/get-company-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Api Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Status](actions/get-api-status.md) | read | Retrieves API status from ProfitWell. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Settings](actions/get-company-settings.md) | read | Retrieves company settings from ProfitWell. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Anonymize Customer By Email](actions/anonymize-customer-by-email.md) | create | Anonymizes a customer in ProfitWell by email address. |
| [Anonymize Customer By ID](actions/anonymize-customer-by-id.md) | create | Anonymizes a customer in ProfitWell by customer ID. |
| [Exclude Customer From Metrics](actions/exclude-customer-from-metrics.md) | create | Excludes a customer from ProfitWell metrics. |
| [Retrieve Customer By ID](actions/retrieve-customer-by-id.md) | read | Retrieves a customer from ProfitWell by customer ID. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in ProfitWell. |

### Customer Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Event](actions/create-customer-event.md) | create | Creates a customer event in ProfitWell. |

### Customer Trait

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Customer Trait](actions/create-or-update-customer-trait.md) | update | Creates or updates a customer trait in ProfitWell. |
| [Get Customer Traits](actions/get-customer-traits.md) | read | Retrieves customer traits from ProfitWell. |
| [Remove Customer Trait](actions/remove-customer-trait.md) | delete | Deletes a customer trait from ProfitWell. |

### Customer Trait Category

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Trait Category](actions/remove-trait-category.md) | delete | Deletes a trait category from ProfitWell. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Metrics](actions/get-daily-metrics.md) | read | Retrieves daily metrics from ProfitWell. |
| [Get Monthly Metrics](actions/get-monthly-metrics.md) | read | Retrieves monthly metrics from ProfitWell. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create | Creates a plan in ProfitWell. |
| [Get Plan IDs](actions/get-plan-ids.md) | read | Retrieves plan IDs from ProfitWell. |
| [List Manually-Added Plans](actions/list-manually-added-plans.md) | read | Retrieves manually added plans from ProfitWell. |
| [Retrieve Plan](actions/retrieve-plan.md) | read | Retrieves a plan from ProfitWell. |
| [Update Plan](actions/update-plan.md) | update | Updates a plan in ProfitWell. |

### Retain

| Action | Operation | Description |
| --- | --- | --- |
| [Stop Retain For Customer](actions/stop-retain-for-customer.md) | create | Stops Retain interventions for a customer in ProfitWell. |

### Retain Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Retain Unsubscribed Customers](actions/list-retain-unsubscribed-customers.md) | read | Retrieves Retain unsubscribed customers from ProfitWell. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Churn Subscription](actions/churn-subscription.md) | delete | Churns a subscription in ProfitWell. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in ProfitWell. |
| [Get Subscription History For User](actions/get-subscription-history-for-user.md) | read | Retrieves subscription history for a user from ProfitWell. |
| [Un-Churn Subscription](actions/un-churn-subscription.md) | update | Reactivates a churned subscription in ProfitWell. |
| [Upgrade Or Downgrade Subscription](actions/upgrade-or-downgrade-subscription.md) | update | Updates a subscription in ProfitWell. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from ProfitWell. |
| [Update User](actions/update-user.md) | update | Updates a user in ProfitWell. |

