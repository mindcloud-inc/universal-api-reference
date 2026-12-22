# <img src="https://images.mindcloud.co/apps/icons/id-wvap25br-logos_1775071518315.jpeg" alt="Reepay logo" width="28" height="28"> Reepay: Universal API

Manage subscriptions, customers, invoices, and payment methods

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reepay/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://frisbii.com
- **Vendor API docs:** https://docs.frisbii.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (32)

### Agreement

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offline Agreement](actions/create-offline-agreement.md) | create | Creates an offline agreement in Reepay. |
| [Delete Gateway Agreement](actions/delete-gateway-agreement.md) | delete | Deletes a gateway agreement from Reepay. |
| [Get Gateway Agreement](actions/get-gateway-agreement.md) | read | Retrieves a gateway agreement from Reepay. |

### Charges

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Charge](actions/cancel-charge.md) | update | Cancels a charge in Reepay. |
| [Cancel Invoice Transaction](actions/cancel-invoice-transaction.md) | update | Cancels an invoice transaction in Reepay. |
| [Create Charge](actions/create-charge.md) | create | Creates a new charge in Reepay. |
| [Get Charge](actions/get-charge.md) | read | Retrieves a charge from Reepay. |
| [List Charges](actions/list-charges.md) | read | Retrieves charges from Reepay. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Reepay. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Reepay. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Reepay. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Reepay. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Reepay. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Invoice](actions/cancel-invoice.md) | update | Cancels an invoice in Reepay. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Reepay. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Reepay. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Add Offline Payment Method](actions/add-offline-payment-method.md) | create | Adds an offline payment method in Reepay. |
| [Add Payment Method](actions/add-payment-method.md) | create | Adds a payment method in Reepay. |
| [Delete Payment Method](actions/delete-payment-method.md) | delete | Deletes a payment method from Reepay. |
| [Get Payment Method](actions/get-payment-method.md) | read | Retrieves a payment method from Reepay. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from Reepay. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create | Creates a new plan in Reepay. |
| [Delete Plan](actions/delete-plan.md) | delete | Deletes an existing plan from Reepay. |
| [Get Current Plan](actions/get-current-plan.md) | read | Retrieves the current plan from Reepay. |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from Reepay. |
| [Update Plan](actions/update-plan.md) | update | Updates an existing plan in Reepay. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels a subscription in Reepay. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Reepay. |
| [Delete Pending Subscription](actions/delete-pending-subscription.md) | delete | Deletes a pending subscription from Reepay. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Reepay. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Reepay. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Reepay. |

