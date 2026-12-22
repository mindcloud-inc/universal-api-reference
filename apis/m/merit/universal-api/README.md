# <img src="https://images.mindcloud.co/apps/icons/android-icon-144x144_1776882724813.png" alt="Merit logo" width="28" height="28"> Merit: Universal API

Manage accounting, invoices, customers, vendors, and reports in Merit

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/merit/latest
- **Category:** Commerce / Accounting
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.merit.ee/en/merit-aktiva/
- **Vendor API docs:** https://api.merit.ee/merit-aktiva-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Taxes](actions/list-taxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-taxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Invoice](actions/create-purchase-invoice.md) | create |  |
| [Get Purchase Invoice Details](actions/get-purchase-invoice-details.md) | read |  |
| [List Purchase Invoices](actions/list-purchase-invoices.md) | read |  |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Purchase Invoice](actions/delete-purchase-invoice.md) | delete |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Invoice PDF](actions/get-sales-invoice-pdf.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Group](actions/create-customer-group.md) | create |  |
| [Create Item Group](actions/create-item-group.md) | create |  |
| [List Item Groups](actions/list-item-groups.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credit Invoice](actions/create-credit-invoice.md) | create |  |
| [Create Invoice From Sales Offer](actions/create-invoice-from-sales-offer.md) | create |  |
| [Create Sales Invoice](actions/create-sales-invoice.md) | create |  |
| [Delete Sales Invoice](actions/delete-sales-invoice.md) | delete |  |
| [Get Sales Invoice Details](actions/get-sales-invoice-details.md) | read |  |
| [List Sales Invoices](actions/list-sales-invoices.md) | read |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [List Items](actions/list-items.md) | read |  |
| [Update Item](actions/update-item.md) | update |  |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Offer](actions/create-sales-offer.md) | create |  |
| [Get Sales Offer Details](actions/get-sales-offer-details.md) | read |  |
| [List Sales Offers](actions/list-sales-offers.md) | read |  |
| [Update Sales Offer](actions/update-sales-offer.md) | update |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Types](actions/list-payment-types.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Of Purchase Invoice](actions/create-payment-of-purchase-invoice.md) | create |  |
| [Create Payment Of Sales Invoice](actions/create-payment-of-sales-invoice.md) | create |  |
| [Create Payment Of Sales Offer](actions/create-payment-of-sales-offer.md) | create |  |
| [Delete Payment](actions/delete-payment.md) | delete |  |
| [List Payments](actions/list-payments.md) | read |  |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Invoice Waiting Approval](actions/create-purchase-invoice-waiting-approval.md) | create |  |

### Recurring Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recurring Invoice](actions/create-recurring-invoice.md) | create |  |
| [Get Recurring Invoice Details](actions/get-recurring-invoice-details.md) | read |  |
| [List Recurring Invoices](actions/list-recurring-invoices.md) | read |  |

### Tax Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Taxes](actions/list-taxes.md) | read |  |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create |  |
| [List Vendors](actions/list-vendors.md) | read |  |

