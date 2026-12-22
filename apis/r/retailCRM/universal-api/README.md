# <img src="https://images.mindcloud.co/apps/icons/retail-crm_1776879403703.png" alt="retailCRM logo" width="28" height="28"> retailCRM: Universal API

Manage customers, orders, tasks, products, and retailCRM reference data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/retailCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.retailcrm.ru
- **Vendor API docs:** https://help.retailcrm.pro/Developers/Index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in retailCRM. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from retailCRM by external ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from retailCRM. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in retailCRM. |

### Fulfillments

| Action | Operation | Description |
| --- | --- | --- |
| [List Delivery Services](actions/list-delivery-services.md) | read | Retrieves delivery services from retailCRM. |
| [List Delivery Types](actions/list-delivery-types.md) | read | Retrieves delivery types from retailCRM. |

### Legal Entities

| Action | Operation | Description |
| --- | --- | --- |
| [List Legal Entities](actions/list-legal-entities.md) | read | Retrieves legal entities from retailCRM. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read | Retrieves sites from retailCRM. |
| [List Stores](actions/list-stores.md) | read | Retrieves stores from retailCRM. |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [List Offers](actions/list-offers.md) | read | Retrieves offers from retailCRM. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in retailCRM. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from retailCRM by external ID. |
| [List Order Methods](actions/list-order-methods.md) | read | Retrieves order methods from retailCRM. |
| [List Order Types](actions/list-order-types.md) | read | Retrieves order types from retailCRM. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from retailCRM. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in retailCRM. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Types](actions/list-payment-types.md) | read | Retrieves payment types from retailCRM. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Statuses](actions/list-payment-statuses.md) | read | Retrieves payment statuses from retailCRM. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from retailCRM. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from retailCRM. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from retailCRM. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Status Groups](actions/list-status-groups.md) | read | Retrieves status groups from retailCRM. |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from retailCRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in retailCRM. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from retailCRM by ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from retailCRM. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in retailCRM. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from retailCRM by ID. |
| [List Users](actions/list-users.md) | read | Retrieves users from retailCRM. |

