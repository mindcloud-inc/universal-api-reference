# <img src="https://images.mindcloud.co/apps/icons/corporate-merch-icon_1775161700067.png" alt="Corporate Merch logo" width="28" height="28"> Corporate Merch: Universal API

Corporate Merch is a swag-management platform for designs, catalogs, orders, shipments, wallets, and organization operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/corporateMerch/latest
- **Category:** Commerce
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.corporatemerch.com
- **Vendor API docs:** https://corporatemerch.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Catalog](actions/list-catalog.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/corporateMerch/actions/list-catalog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Designs To Organization](actions/assign-designs-to-organization.md) | update | Assigns designs to an organization in Corporate Merch. |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in Corporate Merch. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves all organizations from Corporate Merch. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Corporate Merch. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Design](actions/create-design.md) | create | Creates a new design in Corporate Merch. |
| [Customize Product](actions/customize-product.md) | create | Creates a customized product design in Corporate Merch. |
| [Customize Product Async](actions/customize-product-async.md) | create | Creates a customized product design asynchronously in Corporate Merch. |
| [Delete Design](actions/delete-design.md) | delete | Deletes an existing design from Corporate Merch. |
| [Get Catalog By Id](actions/get-catalog-by-id.md) | read | Retrieves a catalog product from Corporate Merch. |
| [Get Catalog Estimated Ship Date](actions/get-catalog-estimated-ship-date.md) | read | Retrieves a catalog product's estimated ship date from Corporate Merch. |
| [Get Design By Id](actions/get-design-by-id.md) | read | Retrieves a design from Corporate Merch. |
| [Get Design Estimated Ship Date](actions/get-design-estimated-ship-date.md) | read | Retrieves a design's estimated ship date from Corporate Merch. |
| [List Catalog](actions/list-catalog.md) | read | Retrieves catalog products from Corporate Merch. |
| [List Designs](actions/list-designs.md) | read | Retrieves all designs from Corporate Merch. |
| [List Organization Designs](actions/list-organization-designs.md) | read | Retrieves designs for an organization in Corporate Merch. |
| [Update Customized Product](actions/update-customized-product.md) | update | Updates a customized product design in Corporate Merch. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | delete | Cancels an existing order in Corporate Merch. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Corporate Merch. |
| [Get Order By Id](actions/get-order-by-id.md) | read | Retrieves an order from Corporate Merch. |
| [List Orders](actions/list-orders.md) | read | Retrieves all orders from Corporate Merch. |
| [Update Order Address](actions/update-order-address.md) | update | Updates an order address in Corporate Merch. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment By Id](actions/get-shipment-by-id.md) | read | Retrieves a shipment from Corporate Merch. |
| [List Order Shipments](actions/list-order-shipments.md) | read | Retrieves shipments for an order in Corporate Merch. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves the credit balance from Corporate Merch. |
| [Get Order Quote](actions/get-order-quote.md) | read | Retrieves an order quote from Corporate Merch. |

