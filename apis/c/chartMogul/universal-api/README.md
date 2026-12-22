# <img src="https://images.mindcloud.co/apps/icons/chart-mogul_1773866895683.png" alt="ChartMogul logo" width="28" height="28"> ChartMogul: Universal API

Track subscription revenue, customers, and retention metrics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chartMogul/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chartmogul.com
- **Vendor API docs:** https://dev.chartmogul.com/docs/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Account Details](actions/retrieve-account-details.md) | read | Retrieves account details from ChartMogul. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from ChartMogul. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from ChartMogul. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from ChartMogul. |

### Customer Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes and Call Logs](actions/list-notes-and-call-logs.md) | read | Retrieves notes and call logs from ChartMogul. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from ChartMogul. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve All Key Metrics](actions/retrieve-all-key-metrics.md) | read | Retrieves all key metrics from ChartMogul. |
| [Retrieve ARR](actions/retrieve-arr.md) | read | Retrieves ARR from ChartMogul. |
| [Retrieve Average Revenue Per Account (ARPA)](actions/retrieve-average-revenue-per-account-arpa.md) | read | Retrieves ARPA from ChartMogul. |
| [Retrieve Average Sale Price (ASP)](actions/retrieve-average-sale-price-asp.md) | read | Retrieves ASP from ChartMogul. |
| [Retrieve Customer Churn Rate](actions/retrieve-customer-churn-rate.md) | read | Retrieves customer churn rate from ChartMogul. |
| [Retrieve Customer Count](actions/retrieve-customer-count.md) | read | Retrieves customer count from ChartMogul. |
| [Retrieve LTV](actions/retrieve-ltv.md) | read | Retrieves LTV from ChartMogul. |
| [Retrieve MRR](actions/retrieve-mrr.md) | read | Retrieves MRR from ChartMogul. |
| [Retrieve MRR Churn Rate](actions/retrieve-mrr-churn-rate.md) | read | Retrieves MRR churn rate from ChartMogul. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from ChartMogul. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from ChartMogul. |
| [List Plans in a Plan Group](actions/list-plans-in-a-plan-group.md) | read | Retrieves plans in a plan group from ChartMogul. |

### Plan Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Plan Groups](actions/list-plan-groups.md) | read | Retrieves plan groups from ChartMogul. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from ChartMogul. |
| [Retrieve Source](actions/retrieve-source.md) | read | Retrieves a source from ChartMogul. |

### Subscription Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Events](actions/list-subscription-events.md) | read | Retrieves subscription events from ChartMogul. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from ChartMogul. |

