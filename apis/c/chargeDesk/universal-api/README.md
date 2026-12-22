# <img src="https://images.mindcloud.co/apps/icons/charge-desk_1776102033114.png" alt="ChargeDesk logo" width="28" height="28"> ChargeDesk: Universal API

ChargeDesk helps support teams manage billing data, charges, customers, subscriptions, products, webhooks, and billing activity across connected payment gateways.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chargeDesk/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chargedesk.com
- **Vendor API docs:** https://chargedesk.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Charges](actions/list-charges.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/list-charges/run" \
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

### Agent Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Activity](actions/list-agent-activity.md) | read | Retrieves agent activity logs from ChargeDesk. |

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Charge](actions/create-charge.md) | create | Creates a new charge in ChargeDesk. |
| [List Charges](actions/list-charges.md) | read | Retrieves charges from ChargeDesk. |
| [Retrieve Charge](actions/retrieve-charge.md) | read | Retrieves a charge from ChargeDesk. |
| [Update Charge](actions/update-charge.md) | update | Updates an existing charge in ChargeDesk. |

### Charge Email

| Action | Operation | Description |
| --- | --- | --- |
| [Email Charge](actions/email-charge.md) | create | Emails a charge from ChargeDesk. |

### Charge Item

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Charge Items](actions/retrieve-charge-items.md) | read | Retrieves charge items from ChargeDesk. |

### Charge Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Charge](actions/preview-charge.md) | read | Retrieves a charge preview from ChargeDesk. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in ChargeDesk. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from ChargeDesk. |
| [Retrieve Customer](actions/retrieve-customer.md) | read | Retrieves a customer from ChargeDesk. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in ChargeDesk. |

### Customer Group

| Action | Operation | Description |
| --- | --- | --- |
| [Group Customers](actions/group-customers.md) | read | Retrieves grouped customers from ChargeDesk. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in ChargeDesk. |
| [List Products](actions/list-products.md) | read | Retrieves products from ChargeDesk. |
| [Retrieve Product](actions/retrieve-product.md) | read | Retrieves a product from ChargeDesk. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in ChargeDesk. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in ChargeDesk. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from ChargeDesk. |
| [Retrieve Subscription](actions/retrieve-subscription.md) | read | Retrieves a subscription from ChargeDesk. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in ChargeDesk. |

### Subscription Cancellation

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Cancellations](actions/list-subscription-cancellations.md) | read | Retrieves subscription cancellations from ChargeDesk. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in ChargeDesk. |

### Webhook Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Notifications](actions/list-webhook-notifications.md) | read | Retrieves webhook notifications from ChargeDesk. |

