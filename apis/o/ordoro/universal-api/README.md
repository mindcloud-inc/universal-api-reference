# <img src="https://images.mindcloud.co/apps/icons/ordoro-icon-square_1775851610736.png" alt="Ordoro logo" width="28" height="28"> Ordoro: Universal API

Ordoro is an inventory, order, shipping, purchasing, and manufacturing operations platform for ecommerce teams. This app wraps the official Ordoro API for products, orders, manufacturing orders, purchase orders, suppliers, warehouses, labels, returns, and company operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ordoro/latest
- **Category:** Commerce
- **Actions:** 54
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ordoro.com
- **Vendor API docs:** https://docs.ordoro.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Authentication Status](actions/check-authentication-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/check-authentication-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (54)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address by ID](actions/get-address-by-id.md) | read | Retrieves an address from Ordoro by ID. |
| [List Addresses](actions/list-addresses.md) | read | Retrieves addresses from Ordoro. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key by ID](actions/get-api-key-by-id.md) | read | Retrieves an API key from Ordoro by ID. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from Ordoro. |

### Cart

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cart](actions/get-cart.md) | read | Retrieves a cart from Ordoro. |
| [List Carts](actions/list-carts.md) | read | Retrieves carts from Ordoro. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Goods Receipt Comments](actions/retrieve-goods-receipt-comments.md) | read | Retrieves comments for an Ordoro goods receipt. |
| [Retrieve Manufacturing Order Comments](actions/retrieve-manufacturing-order-comments.md) | read | Retrieves comments for an Ordoro manufacturing order. |
| [Retrieve Order Comments](actions/retrieve-order-comments.md) | read | Retrieves comments for an Ordoro order. |
| [Retrieve Purchase Order Comments](actions/retrieve-purchase-order-comments.md) | read | Retrieves comments for an Ordoro purchase order. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Info](actions/get-company-info.md) | read | Retrieves company information from Ordoro. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Check Authentication Status](actions/check-authentication-status.md) | read | Retrieves the authentication status from Ordoro. |

### Dropship Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dropship Request for an Order](actions/get-dropship-request-for-an-order.md) | read | Retrieves a dropship request for an Ordoro order. |

### Extra Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Extra Info](actions/get-product-extra-info.md) | read | Retrieves product extra information from Ordoro. |

### Goods Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Goods Receipt by ID](actions/get-goods-receipt-by-id.md) | read | Retrieves a goods receipt from Ordoro by ID. |
| [List Goods Receipts](actions/list-goods-receipts.md) | read | Retrieves goods receipts from Ordoro. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration by ID](actions/get-integration-by-id.md) | read | Retrieves an integration from Ordoro by ID. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from Ordoro. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Ordoro. |

### Manufacturing Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Manufacturing Order by ID](actions/get-manufacturing-order-by-id.md) | read | Retrieves a manufacturing order from Ordoro by ID. |
| [List Manufacturing Orders](actions/list-manufacturing-orders.md) | read | Retrieves manufacturing orders from Ordoro. |

### Manufacturing Order Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Manufacturing Order Counts](actions/get-manufacturing-order-counts.md) | read | Retrieves manufacturing order counts from Ordoro. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Ordoro. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Ordoro. |

### Order Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Counts](actions/get-order-counts.md) | read | Retrieves order counts from Ordoro. |

### Packing List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Packing List by ID](actions/get-packing-list-by-id.md) | read | Retrieves a packing list from Ordoro by ID. |
| [List Packing Lists](actions/list-packing-lists.md) | read | Retrieves packing lists from Ordoro. |

### Parent Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Parent Order Information](actions/get-parent-order-information.md) | read | Retrieves parent order information from Ordoro. |

### Postage Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Postage Account Balance](actions/get-postage-account-balance.md) | read | Retrieves the postage account balance from Ordoro. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product by SKU](actions/get-product-by-sku.md) | read | Retrieves a product from Ordoro by SKU. |
| [List Products](actions/list-products.md) | read | Retrieves products from Ordoro. |

### Product Cart Bridge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Cart Bridge](actions/get-product-cart-bridge.md) | read | Retrieves product cart bridge data from Ordoro. |

### Product Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Images](actions/get-product-images.md) | read | Retrieves product images from Ordoro. |

### Product Kit Graph

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Kit Graph](actions/get-product-kit-graph.md) | read | Retrieves a product kit graph from Ordoro. |

### Product Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Tag by Name](actions/get-product-tag-by-name.md) | read | Retrieves a product tag from Ordoro by name. |
| [List Product Tags](actions/list-product-tags.md) | read | Retrieves product tags from Ordoro. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order by ID](actions/get-purchase-order-by-id.md) | read | Retrieves a purchase order from Ordoro by ID. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from Ordoro. |

### Purchase Order Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order Counts](actions/get-purchase-order-counts.md) | read | Retrieves purchase order counts from Ordoro. |

### Purchase Order Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Purchase Order](actions/preview-purchase-order.md) | read | Retrieves a purchase order preview from Ordoro. |

### Return Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Return Tracking by ID](actions/get-return-tracking-by-id.md) | read | Retrieves a return tracking from Ordoro by ID. |
| [List Return Trackings](actions/list-return-trackings.md) | read | Retrieves return trackings from Ordoro. |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rule by ID](actions/get-rule-by-id.md) | read | Retrieves a rule from Ordoro by ID. |
| [List Rules](actions/list-rules.md) | read | Retrieves rules from Ordoro. |

### Shipper

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipper by ID](actions/get-shipper-by-id.md) | read | Retrieves a shipper from Ordoro by ID. |
| [List Shippers](actions/list-shippers.md) | read | Retrieves shippers from Ordoro. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier by ID](actions/get-supplier-by-id.md) | read | Retrieves a supplier from Ordoro by ID. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Ordoro. |

### Supplier Shipping Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier Shipping Methods](actions/get-supplier-shipping-methods.md) | read | Retrieves supplier shipping methods from Ordoro. |

### Sync State

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cart Sync Setting](actions/get-cart-sync-setting.md) | read | Retrieves cart sync settings from Ordoro. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Ordoro. |
| [Get User by ID](actions/get-user-by-id.md) | read | Retrieves a user from Ordoro by ID. |
| [List Users](actions/list-users.md) | read | Retrieves users from Ordoro. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cart Warehouses](actions/get-cart-warehouses.md) | read | Retrieves warehouses for an Ordoro cart. |

