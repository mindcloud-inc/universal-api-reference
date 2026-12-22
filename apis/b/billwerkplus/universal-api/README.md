# <img src="https://images.mindcloud.co/apps/icons/billwerkplus_1776199731926.png" alt="Billwerkplus logo" width="28" height="28"> Billwerkplus: Universal API

Manage billing, subscriptions, payments, and customer accounts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billwerkplus/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://frisbii.com/
- **Vendor API docs:** https://docs.frisbii.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-current-account.md) | read | Retrieves current account details from Billwerkplus. |

### Add-on

| Action | Operation | Description |
| --- | --- | --- |
| [Create Add-On](actions/create-addon.md) | create | Creates an add-on in Billwerkplus. |
| [Get Add-On](actions/get-add-on.md) | read | Retrieves an add-on from Billwerkplus. |
| [List Add-Ons](actions/list-add-ons.md) | read | Retrieves add-ons from Billwerkplus. |
| [Update Add-On](actions/update-addon.md) | update | Updates an add-on in Billwerkplus. |

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Charge](actions/get-charge.md) | read | Retrieves a charge from Billwerkplus. |
| [List Charges](actions/list-charges.md) | read | Retrieves charges from Billwerkplus. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in Billwerkplus. |
| [Delete Customer](actions/delete-customer.md) | delete | Soft-deletes a customer from Billwerkplus. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Billwerkplus. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Billwerkplus. |
| [Update Customer](actions/update-customer.md) | update | Updates a customer in Billwerkplus. |

### Dispute

| Action | Operation | Description |
| --- | --- | --- |
| [List Disputes](actions/list-disputes.md) | read | Retrieves disputes from Billwerkplus. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Invoice](actions/cancel-invoice.md) | update | Cancels an invoice in Billwerkplus. |
| [Create Invoice for Customer](actions/create-invoice-for-customer.md) | create | Creates an invoice for a Billwerkplus customer. |
| [Create On-Demand Subscription Invoice](actions/create-on-demand-subscription-invoice.md) | create | Creates an on-demand invoice for a Billwerkplus subscription. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Billwerkplus. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Billwerkplus. |
| [Reactivate Invoice](actions/reactivate-invoice.md) | update | Reactivates an invoice in Billwerkplus. |

### Invoice Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Next Subscription Invoice](actions/preview-next-subscription-invoice.md) | read | Retrieves the next invoice preview for a Billwerkplus subscription. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Payment Method](actions/get-subscription-payment-method.md) | read | Retrieves the payment method for a Billwerkplus subscription. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from Billwerkplus. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create | Creates a plan in Billwerkplus. |
| [Get Plan](actions/get-plan.md) | read | Retrieves a plan from Billwerkplus. |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from Billwerkplus. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | delete | Cancels a subscription in Billwerkplus. |
| [Change Next Renewal Date](actions/change-next-renewal-date.md) | update | Updates a subscription's next renewal date in Billwerkplus. |
| [Change Subscription](actions/change-subscription.md) | update | Updates a subscription plan or quantity in Billwerkplus. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in Billwerkplus. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Billwerkplus. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Billwerkplus. |
| [Put Subscription On Hold](actions/put-subscription-on-hold.md) | update | Puts a subscription on hold in Billwerkplus. |
| [Reactivate Subscription](actions/reactivate-subscription.md) | update | Reactivates a subscription on hold in Billwerkplus. |

