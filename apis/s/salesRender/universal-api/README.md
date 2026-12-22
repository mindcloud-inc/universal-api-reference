# <img src="https://images.mindcloud.co/apps/icons/salesrender-icon_1776890033905.png" alt="SalesRender logo" width="28" height="28"> SalesRender: Universal API

Manage SalesRender CRM data, orders, users, items, and settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesRender/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://salesrender.com
- **Vendor API docs:** https://wiki.salesrender.com/en/home/plugin/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query { customersFetcher { customers { id email registeredAt } } }"
  }
}'
```

## Actions (18)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Categories](actions/list-item-categories.md) | read | Retrieves item categories from SalesRender. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from SalesRender. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from SalesRender. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in SalesRender. |
| [List Items](actions/list-items.md) | read | Retrieves items from SalesRender. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in SalesRender. |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [List Offers](actions/list-offers.md) | read | Retrieves offers from SalesRender. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in SalesRender. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from SalesRender. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in SalesRender. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from SalesRender. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from SalesRender. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from SalesRender. |

### Target

| Action | Operation | Description |
| --- | --- | --- |
| [List Targets](actions/list-targets.md) | read | Retrieves targets from SalesRender. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in SalesRender. |
| [List Users](actions/list-users.md) | read | Retrieves users from SalesRender. |
| [Update User](actions/update-user.md) | update | Updates an existing user in SalesRender. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouses from SalesRender. |

