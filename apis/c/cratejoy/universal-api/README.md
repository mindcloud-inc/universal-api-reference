# <img src="https://images.mindcloud.co/apps/icons/cratejoy_1775512696552.png" alt="Cratejoy logo" width="28" height="28"> Cratejoy: Universal API

Manage subscriptions, orders, shipments, and customers in Cratejoy

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cratejoy/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sell.cratejoy.com/
- **Vendor API docs:** https://docs.cratejoy.com/reference/introduction-1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/list-customers/run" \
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

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Address](actions/create-customer-address.md) | create | Creates a customer address in Cratejoy. |
| [List Customer Addresses](actions/list-customer-addresses.md) | read | Retrieves a customer's addresses from Cratejoy. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Cratejoy. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Cratejoy. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Cratejoy. |

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Levels](actions/list-inventory-levels.md) | read | Retrieves inventory levels from Cratejoy. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Cratejoy. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Cratejoy. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Cratejoy. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Cratejoy. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Cratejoy. |
| [List Products](actions/list-products.md) | read | Retrieves products from Cratejoy. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Cratejoy. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from Cratejoy. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Cratejoy. |
| [Update Shipment](actions/update-shipment.md) | update | Updates an existing shipment in Cratejoy. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels a subscription in Cratejoy. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Cratejoy. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Cratejoy. |
| [Reactivate Subscription](actions/reactivate-subscription.md) | update | Reactivates a subscription in Cratejoy. |
| [Skip Subscription](actions/skip-subscription.md) | update | Skips a subscription's next renewal in Cratejoy. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Cratejoy. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Cratejoy. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Cratejoy. |

