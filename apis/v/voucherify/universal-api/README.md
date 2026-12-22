# <img src="https://images.mindcloud.co/apps/icons/voucherify-apple-touch-icon_1775838134660.png" alt="Voucherify logo" width="28" height="28"> Voucherify: Universal API

Voucherify helps teams create, validate, publish, and redeem vouchers, promotions, and loyalty campaigns through the Voucherify REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voucherify/latest
- **Actions:** 51
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.voucherify.io
- **Vendor API docs:** https://docs.voucherify.io/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (51)

### Async Action

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Action](actions/get-async-action.md) | read | Retrieves an async action from Voucherify. |
| [List Async Actions](actions/list-async-actions.md) | read | Retrieves a list of async actions from Voucherify. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Voucherify. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from Voucherify. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Voucherify. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from Voucherify. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Voucherify. |
| [List Categories](actions/list-categories.md) | read | Retrieves a list of categories from Voucherify. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in Voucherify. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Voucherify, or updates an existing one. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Voucherify. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Voucherify. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Voucherify. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Voucherify. |

### Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Export](actions/create-export.md) | create | Creates a new export in Voucherify. |
| [Get Export](actions/get-export.md) | read | Retrieves an export from Voucherify. |
| [List Exports](actions/list-exports.md) | read | Retrieves a list of exports from Voucherify. |

### Loyalty Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Loyalty Campaigns](actions/list-loyalty-campaigns.md) | read | Retrieves a list of loyalty campaigns from Voucherify. |

### Metadata Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metadata Schema](actions/get-metadata-schema.md) | read | Retrieves a metadata schema from Voucherify. |
| [List Metadata Schemas](actions/list-metadata-schemas.md) | read | Retrieves a list of metadata schemas from Voucherify. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Voucherify. |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from Voucherify. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Voucherify, or updates an existing one. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Voucherify. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Voucherify. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Voucherify. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Voucherify. |

### Product Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Collection](actions/get-product-collection.md) | read | Retrieves a product collection from Voucherify. |
| [List Product Collections](actions/list-product-collections.md) | read | Retrieves a list of product collections from Voucherify. |

### Publication

| Action | Operation | Description |
| --- | --- | --- |
| [Create Publication](actions/create-publication.md) | create | Creates a publication in Voucherify for eligible vouchers. |
| [Get Publication](actions/get-publication.md) | read |  |
| [List Publications](actions/list-publications.md) | read | Retrieves a list of publications from Voucherify. |
| [List Voucher Publications](actions/list-voucher-publications.md) | read | Retrieves a voucher's publications from Voucherify. |

### Redemption

| Action | Operation | Description |
| --- | --- | --- |
| [Create Redemption](actions/create-redemption.md) | create | Creates a redemption in Voucherify. |
| [Get Redemption](actions/get-redemption.md) | read | Retrieves a redemption from Voucherify. |
| [List Redemptions](actions/list-redemptions.md) | read | Retrieves a list of redemptions from Voucherify. |
| [List Voucher Redemptions](actions/list-voucher-redemptions.md) | read | Retrieves a voucher's redemptions from Voucherify. |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reward](actions/get-reward.md) | read | Retrieves a reward from Voucherify. |
| [List Rewards](actions/list-rewards.md) | read | Retrieves a list of rewards from Voucherify. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from Voucherify. |
| [List Segments](actions/list-segments.md) | read | Retrieves a list of segments from Voucherify. |

### Validation Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Rule](actions/get-validation-rule.md) | read | Retrieves a validation rule from Voucherify. |
| [List Validation Rules](actions/list-validation-rules.md) | read | Retrieves a list of validation rules from Voucherify. |

### Validation Rule Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Rule Assignment](actions/get-validation-rule-assignment.md) | read |  |
| [List Validation Rule Assignments](actions/list-validation-rule-assignments.md) | read | Retrieves validation rule assignments from Voucherify. |

### Voucher

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voucher](actions/create-voucher.md) | create | Creates a new voucher in Voucherify. |
| [Delete Voucher](actions/delete-voucher.md) | delete | Deletes an existing voucher from Voucherify. |
| [Get Voucher](actions/get-voucher.md) | read | Retrieves a voucher from Voucherify by code or ID. |
| [List Vouchers](actions/list-vouchers.md) | read | Retrieves a list of vouchers from Voucherify. |
| [Update Voucher](actions/update-voucher.md) | update | Updates an existing voucher in Voucherify. |

### Voucher Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Voucher Transactions](actions/list-voucher-transactions.md) | read | Retrieves a voucher's transactions from Voucherify. |

