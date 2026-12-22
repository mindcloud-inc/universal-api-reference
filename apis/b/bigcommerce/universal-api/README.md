# <img src="https://images.mindcloud.co/apps/icons/bigcom_1782232860205.png" alt="BigCommerce logo" width="28" height="28"> BigCommerce: Universal API

Enterprise eCommerce, simplified.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bigcommerce/latest
- **Category:** Commerce
- **Actions:** 65
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Orders](actions/get-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigcommerce/actions/get-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (65)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Channel](actions/create-a-channel.md) | create |  |
| [Get Channel Currency](actions/get-channel-currency.md) | read |  |
| [Get Channel Listings](actions/get-channel-listings.md) | read |  |
| [Get Channels](actions/get-channels.md) | read |  |
| [Get Sites](actions/get-sites.md) | read |  |

### Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cart Item](actions/add-cart-item.md) | create |  |
| [Delete Cart Item](actions/delete-cart-item.md) | delete |  |
| [Get Cart](actions/get-cart.md) | read |  |
| [Get Cart v2](actions/get-cart-v2.md) | read |  |
| [Get Checkout](actions/get-checkout.md) | read |  |
| [Update Checkout](actions/update-checkout.md) | update |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Customers](actions/get-all-customers.md) | read |  |
| [Get All Customers (v2)](actions/get-all-customers-v2.md) | read |  |
| [Get Companies](actions/get-companies.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Create Customer Address](actions/create-customer-address.md) | create |  |
| [List Customer Addresses](actions/list-customer-addresses.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |
| [Update Customer Address](actions/update-customer-address.md) | update |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create |  |
| [Create Refund Quote](actions/create-refund-quote.md) | create |  |

### Metafield

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Metafield](actions/create-product-metafield.md) | create |  |
| [Update Product Metafield](actions/update-product-metafield.md) | update |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Coupons](actions/get-order-coupons.md) | read | Lists all order coupons. Optional parameters can be passed in. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accepted Payment Methods](actions/get-accepted-payment-methods.md) | read |  |

### Product Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Image](actions/create-product-image.md) | create |  |
| [Update Product Image](actions/update-product-image.md) | update |  |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Modifier](actions/create-product-modifier.md) | create |  |
| [Create Product Variant](actions/create-product-variant.md) | create |  |
| [Create Product Variant Image](actions/create-product-variant-image.md) | create |  |
| [Create Product Variant Option](actions/create-product-variant-option.md) | create |  |
| [Get All Product Variant Options](actions/get-all-product-variant-options.md) | read |  |
| [Get All Product Variants](actions/get-all-product-variants.md) | read |  |
| [Get All Product Modifiers](actions/get-all-products-modifiers.md) | read |  |
| [Get Product Metafield](actions/get-product-metafield.md) | read |  |
| [Get Product Metafields](actions/get-product-metafields.md) | read |  |
| [Update Product Variant](actions/update-product-variant.md) | update |  |
| [Update Product Variant Option](actions/update-product-variant-option.md) | update |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Create Products Channel Assignments](actions/create-products-channel-assignments.md) | update |  |
| [Delete Product Image](actions/delete-product-image.md) | delete |  |
| [Get a Product](actions/get-a-product.md) | read |  |
| [Get All Product Images](actions/get-all-product-images.md) | read |  |
| [Get Product Channel Assignments](actions/get-product-channel-assignments.md) | read |  |
| [Get Products](actions/get-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipping For Order](actions/create-shipping-for-order.md) | create |  |
| [Get Order Custom Fields](actions/get-order-custom-fields.md) | read | Gets the order by the ID |
| [Get Order Shipping Addresses](actions/get-order-shipping-addresses.md) | read | Gets the shipping addresses in an order |
| [Get Orders](actions/get-orders.md) | read | Gets all orders |
| [Get Products In Order](actions/get-products-in-order.md) | read | Gets the products listed in the order |
| [Get Shipment from Order](actions/get-shipment-from-order.md) | read |  |
| [Update Order](actions/update-order.md) | update | Updates an Order |
| [Update Shipping for Order](actions/update-shipping-for-order.md) | update |  |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Countries](actions/get-all-countries.md) | read |  |
| [Get All States By Country](actions/get-all-states-by-country.md) | read |  |
| [Get Order Statuses](actions/get-order-statuses.md) | read |  |
| [Get Shipping Method](actions/get-shipping-methods.md) | read |  |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store Information](actions/get-store-information.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Transactions](actions/list-order-transactions.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhooks](actions/get-webhooks.md) | read |  |
| [Get Webhooks Admin Info](actions/get-webhooks-admin-info.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

