# <img src="https://images.mindcloud.co/apps/icons/gelato_1776722246671.png" alt="Gelato logo" width="28" height="28"> Gelato: Universal API

Gelato API integration

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gelato/latest
- **Category:** Commerce
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gelato.com/
- **Vendor API docs:** https://dashboard.gelato.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Catalogs](actions/list-catalogs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/list-catalogs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog](actions/get-catalog.md) | read | Retrieves a product catalog from Gelato by ID. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List Catalogs](actions/list-catalogs.md) | read | Finds available product catalogs in Gelato. |

### Cover Dimensions

| Action | Operation | Description |
| --- | --- | --- |
| [Cover Dimensions](actions/cover-dimensions.md) | read | Retrieves cover dimensions for a Gelato product. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order v2](actions/cancel-order-v2.md) | update | Cancels an order in Gelato v2 by order reference ID. |
| [Cancel Order v3](actions/cancel-order-v3.md) | update | Cancels an order in Gelato v3. |
| [Cancel Order v4](actions/cancel-order-v4.md) | update | Cancels an order in Gelato v4. |
| [Create Order v2](actions/create-order-v2.md) | create | Creates an order in Gelato v2 from a promise UID. |
| [Create Order v3](actions/create-order-v3.md) | create | Creates an order in Gelato v3. |
| [Create Order v4](actions/create-order-v4.md) | create | Creates an order in Gelato v4. |
| [Delete Draft Order v3](actions/delete-draft-order-v3.md) | delete | Deletes a draft order from Gelato v3. |
| [Delete Draft Order v4](actions/delete-draft-order-v4.md) | delete | Deletes a draft order from Gelato v4. |
| [Get Order Status v2](actions/get-order-status-v2.md) | read | Retrieves order status details from Gelato v2. |
| [Get Order v3](actions/get-order-v3.md) | read | Retrieves an order from Gelato v3. |
| [Get Order v4](actions/get-order-v4.md) | read | Retrieves an order from Gelato v4. |
| [Get Shipping Address v2](actions/get-shipping-address-v2.md) | read | Retrieves a shipping address for an order in Gelato v2. |
| [Get Shipping Address v3](actions/get-shipping-address-v3.md) | read | Retrieves a shipping address for an order in Gelato v3. |
| [Patch Draft Order v3](actions/patch-draft-order-v3.md) | update | Converts a draft order into a regular order in Gelato v3. |
| [Patch Draft Order v4](actions/patch-draft-order-v4.md) | update | Converts a draft order into a regular order in Gelato v4. |
| [Update Shipping Address v2](actions/update-shipping-address-v2.md) | update | Updates an order shipping address in Gelato v2. |
| [Update Shipping Address v3](actions/update-shipping-address-v3.md) | update | Updates an order shipping address in Gelato v3. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Search Orders v3](actions/search-orders-v3.md) | read | Finds orders in Gelato v3 by filters. |
| [Search Orders v4](actions/search-orders-v4.md) | read | Finds orders in Gelato v4 by filters. |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [Price](actions/price.md) | read | Retrieves product prices from Gelato by country and currency. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Gelato by ID. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Search Products](actions/search-products.md) | read | Finds products in a Gelato catalog by attributes. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Quote Order v2](actions/quote-order-v2.md) | read | Retrieves shipping options and promise UIDs in Gelato v2. |
| [Quote Order v3](actions/quote-order-v3.md) | read | Retrieves shipping quotes for order items in Gelato v3. |
| [Quote Order v4](actions/quote-order-v4.md) | read | Retrieves shipping quotes for order items in Gelato v4. |

### Shipment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Shipment Methods](actions/shipment-methods.md) | read | Finds Gelato shipment methods by destination country. |

### Stock Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Stock Availability](actions/stock-availability.md) | read | Retrieves regional stock availability for Gelato products. |

