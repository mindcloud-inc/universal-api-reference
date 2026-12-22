# <img src="https://images.mindcloud.co/apps/icons/images-5_1775763431407.jpeg" alt="WeForest logo" width="28" height="28"> WeForest: Universal API

WeForest API for managing users, customers, projects, trees, tree-planting orders, and donation forms.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weForest/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://weforest.org
- **Vendor API docs:** https://docs.weforest.org

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all users](actions/get-all-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weForest/actions/get-all-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [Create a donation form checkout session](actions/create-a-donation-form-checkout-session.md) | create | Creates a donation form checkout session in WeForest. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get customer record](actions/get-customer-record.md) | read | Retrieves a customer record from WeForest. |
| [Update customer record](actions/update-customer-record.md) | update | Updates an existing customer in WeForest. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get donation form](actions/get-donation-form.md) | read | Retrieves a donation form from WeForest. |

### Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [Add item(s) to tree-planting order](actions/add-item-s-to-tree-planting-order.md) | create | Adds items to a tree-planting order in WeForest. |
| [Delete order item](actions/delete-order-item.md) | delete | Deletes an existing tree-planting order item from WeForest. |
| [Get order item](actions/get-order-item.md) | read | Retrieves a tree-planting order item from WeForest. |
| [Update order item](actions/update-order-item.md) | update | Updates an existing tree-planting order item in WeForest. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Delete tree-planting request](actions/delete-tree-planting-request.md) | delete | Deletes an existing tree-planting request from WeForest. |
| [Get all tree-planting requests](actions/get-all-tree-planting-requests.md) | read | Retrieves all tree-planting requests from WeForest. |
| [Get all trees for customer](actions/get-all-trees-for-customer.md) | read | Retrieves all trees for a customer in WeForest. |
| [Get tree-planting request](actions/get-tree-planting-request.md) | read | Retrieves a tree-planting request from WeForest. |
| [Plant a new tree for customer](actions/plant-a-new-tree-for-customer.md) | create | Creates a new tree for a customer in WeForest. |
| [Plant a tree](actions/plant-a-tree.md) | create | Creates a new tree-planting request in WeForest. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get all projects](actions/get-all-projects.md) | read | Retrieves all project records from WeForest. |
| [Get all projects customer has supported](actions/get-all-projects-customer-has-supported.md) | read | Retrieves all supported projects for a customer in WeForest. |
| [Get project](actions/get-project.md) | read | Retrieves a project from WeForest. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new user for customer](actions/create-a-new-user-for-customer.md) | create | Creates a new customer user in WeForest. |
| [Delete user record](actions/delete-user-record.md) | delete | Deletes an existing user from WeForest. |
| [Get all customer users](actions/get-all-customer-users.md) | read | Retrieves all users for a customer in WeForest. |
| [Get all users](actions/get-all-users.md) | read | Retrieves all user records from WeForest. |
| [Get authenticated user record](actions/get-authenticated-user-record.md) | read | Retrieves the authenticated user's record from WeForest. |
| [Get user record](actions/get-user-record.md) | read | Retrieves a user record from WeForest. |
| [Update user record](actions/update-user-record.md) | update | Updates an existing user in WeForest. |

