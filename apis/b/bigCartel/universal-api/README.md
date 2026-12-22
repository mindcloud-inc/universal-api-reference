# <img src="https://images.mindcloud.co/apps/icons/images-12_1775826994367.png" alt="Big Cartel logo" width="28" height="28"> Big Cartel: Universal API

Manage Big Cartel products, orders, discounts, pages, and shipments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bigCartel/latest
- **Category:** Commerce
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bigcartel.com/
- **Vendor API docs:** https://developers.bigcartel.com/api/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigCartel/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Abandoned Cart](actions/get-abandoned-cart.md) | read | Retrieves an abandoned cart from Big Cartel. |
| [Get All Abandoned Carts](actions/get-all-abandoned-carts.md) | read | Retrieves abandoned carts from Big Cartel. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a category in Big Cartel. |
| [Delete Category](actions/delete-category.md) | delete | Deletes a category from Big Cartel. |
| [Get All Categories](actions/get-all-categories.md) | read | Retrieves categories from Big Cartel. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Big Cartel. |
| [Reposition Categories](actions/reposition-categories.md) | update | Updates category positions in Big Cartel. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in Big Cartel. |

### Discounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Discount](actions/create-discount.md) | create | Creates a discount in Big Cartel. |
| [Delete Discount](actions/delete-discount.md) | delete | Deletes a discount from Big Cartel. |
| [Get All Discounts](actions/get-all-discounts.md) | read | Retrieves discounts from Big Cartel. |
| [Get Discount](actions/get-discount.md) | read | Retrieves a discount from Big Cartel. |
| [Update Discount](actions/update-discount.md) | update | Updates an existing discount in Big Cartel. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Orders](actions/get-all-orders.md) | read | Retrieves orders from Big Cartel. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Big Cartel. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Big Cartel. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Big Cartel. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a page in Big Cartel. |
| [Get All Pages](actions/get-all-pages.md) | read | Retrieves pages from Big Cartel. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Big Cartel. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Big Cartel. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Products](actions/get-all-products.md) | read | Retrieves products from Big Cartel. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Big Cartel. |
| [Reposition Products](actions/reposition-products.md) | update | Updates product positions in Big Cartel. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Big Cartel. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create | Creates a shipment for a Big Cartel order. |
| [Delete Shipment](actions/delete-shipment.md) | delete | Deletes a shipment from a Big Cartel order. |
| [Get All Shipments](actions/get-all-shipments.md) | read | Retrieves shipments from a Big Cartel order. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from a Big Cartel order. |
| [Update Shipment](actions/update-shipment.md) | update | Updates a shipment for a Big Cartel order. |

