# <img src="https://images.mindcloud.co/apps/icons/syntage_1776290886391.png" alt="Syntage logo" width="28" height="28"> Syntage: Universal API

Access Syntage entities, invoices, tax records, webhook activity, and financial insights from your Syntage organization.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/syntage/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.syntage.com
- **Vendor API docs:** https://docs.syntage.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Entities](actions/list-entities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Accounts Payable Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounts Payable Insight](actions/get-accounts-payable-insight.md) | read | Retrieves accounts payable insight for an entity in Syntage. |

### Accounts Receivable Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounts Receivable Insight](actions/get-accounts-receivable-insight.md) | read | Retrieves accounts receivable insight for an entity in Syntage. |

### Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credential](actions/get-credential.md) | read | Retrieves a credential from Syntage. |
| [List Credentials](actions/list-credentials.md) | read | Retrieves credentials from Syntage. |

### Employees Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employees Insight](actions/get-employees-insight.md) | read | Retrieves employee insight for an entity in Syntage. |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity](actions/get-entity.md) | read | Retrieves an entity from Syntage. |
| [List Entities](actions/list-entities.md) | read | Retrieves entities from Syntage. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Syntage. |
| [List Events](actions/list-events.md) | read | Retrieves events from Syntage. |

### Expenditures Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expenditures Insight](actions/get-expenditures-insight.md) | read | Retrieves expenditures insight for an entity in Syntage. |

### Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extraction](actions/get-extraction.md) | read | Retrieves an extraction from Syntage. |
| [List Extractions](actions/list-extractions.md) | read | Retrieves extractions from Syntage. |

### Financial Ratios Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Financial Ratios Insight](actions/get-financial-ratios-insight.md) | read | Retrieves financial ratios insight for an entity in Syntage. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Syntage. |
| [List Entity Invoices](actions/list-entity-invoices.md) | read | Retrieves invoices for an entity in Syntage. |

### Invoice Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Entity Invoice Line Items](actions/list-entity-invoice-line-items.md) | read | Retrieves invoice line items for an entity in Syntage. |

### Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice Payment](actions/get-invoice-payment.md) | read | Retrieves an invoice payment from Syntage. |
| [List Entity Invoice Payments](actions/list-entity-invoice-payments.md) | read | Retrieves invoice payments for an entity in Syntage. |

### Sales Revenue Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Revenue Insight](actions/get-sales-revenue-insight.md) | read | Retrieves sales revenue insight for an entity in Syntage. |

### Scheduler

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scheduler](actions/get-scheduler.md) | read | Retrieves a scheduler from Syntage. |
| [List Schedulers](actions/list-schedulers.md) | read | Retrieves schedulers from Syntage. |

### Tax Compliance Check

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tax Compliance Check](actions/get-tax-compliance-check.md) | read | Retrieves a tax compliance check from Syntage. |
| [List Entity Tax Compliance Checks](actions/list-entity-tax-compliance-checks.md) | read | Retrieves tax compliance checks for an entity in Syntage. |

### Tax Return

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tax Return](actions/get-tax-return.md) | read | Retrieves a tax return from Syntage. |
| [List Entity Tax Returns](actions/list-entity-tax-returns.md) | read | Retrieves tax returns for an entity in Syntage. |

### Tax Return Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tax Return Data](actions/get-tax-return-data.md) | read | Retrieves tax return data from Syntage. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Endpoint](actions/get-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Syntage. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves webhook endpoints from Syntage. |

### Webhook Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Request](actions/get-webhook-request.md) | read | Retrieves a webhook request from Syntage. |
| [List Webhook Requests](actions/list-webhook-requests.md) | read | Retrieves webhook requests from Syntage. |

