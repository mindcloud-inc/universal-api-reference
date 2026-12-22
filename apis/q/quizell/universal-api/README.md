# <img src="https://images.mindcloud.co/apps/icons/quizell_1774871454608.png" alt="Quizell logo" width="28" height="28"> Quizell: Universal API

Build quizzes, manage products, and capture customer responses

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quizell/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quizell.com
- **Vendor API docs:** https://docs.quizell.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Products](actions/search-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quizell/actions/search-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (15)

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Custom Field](actions/create-customer-custom-field.md) | create | Creates a customer custom field in Quizell. |
| [Delete Customer Custom Field](actions/delete-customer-custom-field.md) | delete | Deletes a customer custom field from Quizell. |
| [List Customer Custom Fields](actions/list-customer-custom-fields.md) | read | Retrieves customer custom fields from Quizell. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Quizell. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Quizell. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Quizell by ID. |
| [List Customers](actions/list-customers.md) | read | Finds customers in Quizell with search and pagination. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Quizell. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Products](actions/batch-products.md) | create | Creates multiple products in Quizell. |
| [Create Product](actions/create-product.md) | create | Creates a new product in Quizell. |
| [Delete Multiple Products](actions/delete-multiple-products.md) | delete | Deletes multiple products from Quizell. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Quizell. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Quizell by ID. |
| [Search Products](actions/search-products.md) | read | Finds products in Quizell by title or SKU. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Quizell. |

