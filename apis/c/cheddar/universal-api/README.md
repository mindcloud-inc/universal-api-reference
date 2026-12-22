# <img src="https://images.mindcloud.co/apps/icons/cheddar_1774877178473.png" alt="Cheddar logo" width="28" height="28"> Cheddar: Universal API

Cheddar handles subscription billing with pricing plans, customer subscriptions, tracked usage, invoices, charges, refunds, and promotions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cheddar/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getcheddar.com
- **Vendor API docs:** https://docs.getcheddar.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Pricing Plans](actions/list-pricing-plans.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cheddar/actions/list-pricing-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Charge or Credit](actions/add-custom-charge-or-credit.md) | create | Creates a custom charge or credit in Cheddar. |
| [Delete Custom Charge or Credit](actions/delete-custom-charge-or-credit.md) | delete | Deletes a custom charge or credit from Cheddar. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer and subscription in Cheddar. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Cheddar. |
| [Get Customer](actions/get-customer.md) | read | Retrieves customer billing details from Cheddar. |
| [Import Customers](actions/import-customers.md) | create | Imports existing customer records into Cheddar. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer billing records from Cheddar. |
| [Update Customer](actions/update-customer.md) | update | Updates existing customer details in Cheddar. |
| [Update Customer and Subscription](actions/update-customer-and-subscription.md) | update | Updates customer and subscription details in Cheddar. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create One-Time Invoice](actions/create-one-time-invoice.md) | create | Creates a one-time invoice in Cheddar. |
| [Issue Void](actions/issue-void.md) | update | Voids a billed invoice transaction in Cheddar. |
| [Issue Void or Refund](actions/issue-void-or-refund.md) | update | Voids or refunds a billed invoice in Cheddar. |
| [Run Outstanding Invoice](actions/run-outstanding-invoice.md) | update | Executes an outstanding invoice in Cheddar. |
| [Send or Resend Invoice Email](actions/send-or-resend-invoice-email.md) | update | Sends or resends an invoice email in Cheddar. |

### Pricing Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pricing Plan](actions/get-pricing-plan.md) | read | Retrieves pricing plan details from Cheddar. |
| [List Pricing Plans](actions/list-pricing-plans.md) | read | Retrieves pricing plan records from Cheddar. |

### Promotion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Promotion](actions/get-promotion.md) | read | Retrieves promotion coupon details from Cheddar. |
| [List Promotions](actions/list-promotions.md) | read | Retrieves promotion coupon records from Cheddar. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Issue Refund](actions/issue-refund.md) | create | Creates a refund for a billed invoice in Cheddar. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels an existing customer subscription in Cheddar. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Cheddar. |

### Tracked Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item Quantity](actions/add-item-quantity.md) | update | Increments a customer item quantity in Cheddar. |
| [Remove Item Quantity](actions/remove-item-quantity.md) | update | Decrements a customer item quantity in Cheddar. |
| [Set Item Quantity](actions/set-item-quantity.md) | update | Sets a customer item quantity in Cheddar. |

