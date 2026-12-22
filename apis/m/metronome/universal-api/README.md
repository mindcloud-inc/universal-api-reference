# <img src="https://images.mindcloud.co/apps/icons/metronome-logo-png-seeklogo-454949_1776785882041.png" alt="Metronome logo" width="28" height="28"> Metronome: Universal API

Manage customers, contracts, usage billing, invoices, and credits

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/metronome/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://metronome.com
- **Vendor API docs:** https://docs.metronome.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Billable Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billable Metric](actions/create-billable-metric.md) | create | Creates a new billable metric in Metronome. |
| [Get Billable Metric](actions/get-billable-metric.md) | read | Retrieves a billable metric from Metronome. |
| [List Billable Metrics](actions/list-billable-metrics.md) | read | Retrieves billable metrics from Metronome. |
| [Update Billable Metric](actions/update-billable-metric.md) | update | Updates an existing billable metric in Metronome. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract](actions/create-contract.md) | create | Creates a new contract in Metronome. |
| [Edit Contract](actions/edit-contract.md) | update | Updates an existing contract in Metronome. |
| [Get Contract](actions/get-contract.md) | read | Retrieves a contract from Metronome. |
| [List Customer Contracts](actions/list-customer-contracts.md) | read | Retrieves contracts for a customer from Metronome. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Metronome. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Metronome. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Metronome. |
| [Set Customer Ingest Aliases](actions/set-customer-ingest-aliases.md) | update | Creates or updates customer ingest aliases in Metronome. |
| [Update Customer Configuration](actions/update-customer-configuration.md) | update | Updates a customer configuration in Metronome. |
| [Update Customer Name](actions/update-customer-name.md) | update | Updates a customer name in Metronome. |

### Customer Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Net Balance](actions/get-customer-net-balance.md) | read | Retrieves a customer's net balance from Metronome. |
| [List Customer Balances](actions/list-customer-balances.md) | read | Retrieves balances for a customer from Metronome. |

### Customer Billing Provider Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Billing Provider Configurations](actions/get-customer-billing-provider-configurations.md) | read | Retrieves customer billing provider configurations from Metronome. |
| [Set Customer Billing Provider Configurations](actions/set-customer-billing-provider-configurations.md) | update | Updates customer billing provider configurations in Metronome. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Ingest Events](actions/ingest-events.md) | create | Ingests events into Metronome. |
| [Search Events](actions/search-events.md) | read | Finds events in Metronome by transaction ID. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Metronome. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Metronome. |

### Usage Aggregate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batched Usage Data](actions/get-batched-usage-data.md) | read | Retrieves batched usage data from Metronome. |
| [Get Usage Data With Paginated Groupings](actions/get-usage-data-with-paginated-groupings.md) | read | Retrieves paginated grouped usage data from Metronome. |

