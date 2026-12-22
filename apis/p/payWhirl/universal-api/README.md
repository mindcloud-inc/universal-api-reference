# <img src="https://images.mindcloud.co/apps/icons/pay-whirl_1775576504140.png" alt="PayWhirl logo" width="28" height="28"> PayWhirl: Universal API

Manage PayWhirl customers, plans, subscriptions, invoices, charges, and saved cards through the official PayWhirl API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/payWhirl/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.paywhirl.com
- **Vendor API docs:** https://api.paywhirl.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Connection](actions/test-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/test-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Address](actions/create-customer-address.md) | create | Creates a new customer address in PayWhirl. |
| [Delete Customer Address](actions/delete-customer-address.md) | delete | Deletes an existing customer address from PayWhirl. |
| [Get Customer Address](actions/get-customer-address.md) | read | Retrieves a customer address from PayWhirl by ID. |
| [List Customer Addresses](actions/list-customer-addresses.md) | read | Retrieves a customer's addresses from PayWhirl. |
| [Update Customer Address](actions/update-customer-address.md) | update | Updates an existing customer address in PayWhirl. |

### Charges

| Action | Operation | Description |
| --- | --- | --- |
| [Create Charge](actions/create-charge.md) | create | Creates a new charge in PayWhirl. |
| [Get Charge](actions/get-charge.md) | read | Retrieves a charge from PayWhirl by ID. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Test Connection](actions/test-connection.md) | read | Retrieves connection details from PayWhirl. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in PayWhirl. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from PayWhirl. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from PayWhirl by ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from PayWhirl. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in PayWhirl. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Add Promo To Invoice](actions/add-promo-to-invoice.md) | update | Adds a promo code to a PayWhirl invoice. |
| [Change Invoice Payment Method](actions/change-invoice-payment-method.md) | update | Changes an invoice's payment method in PayWhirl. |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in PayWhirl. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an existing invoice from PayWhirl. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from PayWhirl by ID. |
| [List Customer Invoices](actions/list-customer-invoices.md) | read | Retrieves a customer's invoices from PayWhirl. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from PayWhirl. |
| [Mark Invoice As Paid](actions/mark-invoice-as-paid.md) | update | Marks an invoice as paid in PayWhirl. |
| [Process Invoice](actions/process-invoice.md) | update | Processes an invoice in PayWhirl. |
| [Remove Promo From Invoice](actions/remove-promo-from-invoice.md) | update | Removes a promo code from a PayWhirl invoice. |
| [Update Invoice Items](actions/update-invoice-items.md) | update | Updates invoice line items in PayWhirl. |
| [Update Invoice Next Payment Date](actions/update-invoice-next-payment-date.md) | update | Updates an invoice's next payment date in PayWhirl. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a new card in PayWhirl. |
| [Delete Card](actions/delete-card.md) | delete | Deletes an existing card from PayWhirl. |
| [Get Card](actions/get-card.md) | read | Retrieves a card from PayWhirl by ID. |
| [List Customer Cards](actions/list-customer-cards.md) | read | Retrieves a customer's cards from PayWhirl. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a refund for a PayWhirl charge. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from PayWhirl. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create | Creates a new subscription plan in PayWhirl. |
| [Get Plan](actions/get-plan.md) | read | Retrieves a subscription plan from PayWhirl by ID. |
| [List Plans](actions/list-plans.md) | read | Retrieves subscription plans from PayWhirl. |
| [Update Plan](actions/update-plan.md) | update | Updates an existing subscription plan in PayWhirl. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | delete | Cancels a subscription in PayWhirl. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in PayWhirl. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from PayWhirl by ID. |
| [List Customer Subscriptions](actions/list-customer-subscriptions.md) | read | Retrieves a customer's subscriptions from PayWhirl. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in PayWhirl. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Profile](actions/get-customer-profile.md) | read | Retrieves a customer's profile from PayWhirl. |

