# <img src="https://images.mindcloud.co/apps/icons/favicon-developers-farmbrite-com-48x48_1776885454960.png" alt="Farmbrite logo" width="28" height="28"> Farmbrite: Universal API

Farmbrite is farm management software for livestock, crops, inventory, orders, tasks, and day-to-day farm operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/farmbrite/latest
- **Category:** Commerce / ERP
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://farmbrite.com
- **Vendor API docs:** https://developers.farmbrite.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (39)

### Animals

| Action | Operation | Description |
| --- | --- | --- |
| [Create animal](actions/create-animal.md) | create | Creates a new animal in Farmbrite. |
| [Delete animal](actions/delete-animal.md) | delete | Deletes an existing animal from Farmbrite. |
| [List animals](actions/list-animals.md) | read | Retrieves a list of animals from Farmbrite. |
| [Retrieve animal](actions/retrieve-animal.md) | read | Retrieves a specific animal from Farmbrite. |
| [Update animal](actions/update-animal.md) | update | Updates an existing animal in Farmbrite. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create contact](actions/create-contact.md) | create | Creates a new contact in Farmbrite. |
| [Delete contact](actions/delete-contact.md) | delete | Deletes an existing contact from Farmbrite. |
| [List contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Farmbrite. |
| [Retrieve contact](actions/retrieve-contact.md) | read | Retrieves a specific contact from Farmbrite. |
| [Update contact](actions/update-contact.md) | update | Updates an existing contact in Farmbrite. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create order](actions/create-order.md) | create | Creates a new order in Farmbrite. |
| [Delete order](actions/delete-order.md) | delete | Deletes an existing order from Farmbrite. |
| [List orders](actions/list-orders.md) | read | Retrieves a list of orders from Farmbrite. |
| [Retrieve order](actions/retrieve-order.md) | read | Retrieves a specific order from Farmbrite. |

### Plots

| Action | Operation | Description |
| --- | --- | --- |
| [Create plot](actions/create-plot.md) | create | Creates a new plot in Farmbrite. |
| [Delete plot](actions/delete-plot.md) | delete | Deletes an existing plot from Farmbrite. |
| [List plots](actions/list-plots.md) | read | Retrieves a list of plots from Farmbrite. |
| [Retrieve plot](actions/retrieve-plot.md) | read | Retrieves a specific plot from Farmbrite. |
| [Update plot](actions/update-plot.md) | update | Updates an existing plot in Farmbrite. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create product](actions/create-product.md) | create | Creates a new product in Farmbrite. |
| [Delete product](actions/delete-product.md) | delete | Deletes an existing product from Farmbrite. |
| [List products](actions/list-products.md) | read | Retrieves a list of products from Farmbrite. |
| [Retrieve product](actions/retrieve-product.md) | read | Retrieves a specific product from Farmbrite. |
| [Update product](actions/update-product.md) | update | Updates an existing product in Farmbrite. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create task](actions/create-task.md) | create | Creates a new task in Farmbrite. |
| [Delete task](actions/delete-task.md) | delete | Deletes an existing task from Farmbrite. |
| [List tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Farmbrite. |
| [Retrieve task](actions/retrieve-task.md) | read | Retrieves a specific task from Farmbrite. |
| [Update task](actions/update-task.md) | update | Updates an existing task in Farmbrite. |

### Tools

| Action | Operation | Description |
| --- | --- | --- |
| [Create tool](actions/create-tool.md) | create | Creates a new tool in Farmbrite. |
| [Delete tool](actions/delete-tool.md) | delete | Deletes an existing tool from Farmbrite. |
| [List tools](actions/list-tools.md) | read | Retrieves a list of tools from Farmbrite. |
| [Retrieve tool](actions/retrieve-tool.md) | read | Retrieves a specific tool from Farmbrite. |
| [Update tool](actions/update-tool.md) | update | Updates an existing tool in Farmbrite. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create transaction](actions/create-transaction.md) | create | Creates a new transaction in Farmbrite. |
| [Delete transaction](actions/delete-transaction.md) | delete | Deletes an existing transaction from Farmbrite. |
| [List transactions](actions/list-transactions.md) | read | Retrieves a list of transactions from Farmbrite. |
| [Retrieve transaction](actions/retrieve-transaction.md) | read | Retrieves a specific transaction from Farmbrite. |
| [Update transaction](actions/update-transaction.md) | update | Updates an existing transaction in Farmbrite. |

