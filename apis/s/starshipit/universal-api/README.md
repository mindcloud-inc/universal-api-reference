# <img src="https://images.mindcloud.co/apps/icons/starshipit_1773945470759.png" alt="Starshipit logo" width="28" height="28"> Starshipit: Universal API

Manage shipping orders, labels, tracking, rates, and manifests

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/starshipit/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://starshipit.com
- **Vendor API docs:** https://api-docs.starshipit.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders (Unshipped)](actions/list-orders-unshipped.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-orders-unshipped/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Add Address](actions/add-address.md) | create |  |
| [Delete Address](actions/delete-address.md) | delete |  |
| [List Filtered Addresses](actions/list-filtered-addresses.md) | read |  |
| [Update Address](actions/update-address.md) | update |  |

### Delivery Service

| Action | Operation | Description |
| --- | --- | --- |
| [Delivery Services](actions/delivery-services.md) | read |  |

### Manifest

| Action | Operation | Description |
| --- | --- | --- |
| [List Manifests](actions/list-manifests.md) | read |  |
| [Manifest by Carrier](actions/manifest-by-carrier.md) | update |  |
| [Manifest Orders (Orders)](actions/manifest-orders-orders.md) | update |  |
| [Manifest Orders (Shipments)](actions/manifest-orders-shipments.md) | update |  |

### Manifest File

| Action | Operation | Description |
| --- | --- | --- |
| [List Manifest Files](actions/list-manifest-files.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Order](actions/archive-order.md) | update |  |
| [Assign Orders](actions/assign-orders.md) | update |  |
| [Batch Update Orders](actions/batch-update-orders.md) | update |  |
| [Create Order](actions/create-order.md) | create |  |
| [Create Orders](actions/create-orders.md) | create |  |
| [Create Tracking Only Order](actions/create-tracking-only-order.md) | create |  |
| [Delete Order](actions/delete-order.md) | delete |  |
| [Get Order(s)](actions/get-order-s.md) | read |  |
| [List Orders (Delivered)](actions/list-orders-delivered.md) | read |  |
| [List Orders (Printed or Unmanifested)](actions/list-orders-printed-or-unmanifested.md) | read |  |
| [List Orders (Shipped)](actions/list-orders-shipped.md) | read |  |
| [List Orders Summary](actions/list-orders-summary.md) | read |  |
| [List Orders (Unshipped)](actions/list-orders-unshipped.md) | read |  |
| [List Suggested Merges](actions/list-suggested-merges.md) | read |  |
| [Merge Orders](actions/merge-orders.md) | update |  |
| [Print Packing Slips](actions/print-packing-slips.md) | update |  |
| [Restore Order](actions/restore-order.md) | update |  |
| [Search Orders](actions/search-orders.md) | read |  |
| [Update Order](actions/update-order.md) | update |  |
| [Update Orders](actions/update-orders.md) | update |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product](actions/add-product.md) | create |  |
| [Delete Product or All Products](actions/delete-product-or-all-products.md) | delete |  |
| [Search Products](actions/search-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rates](actions/get-rates.md) | read |  |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Shipment](actions/clone-shipment.md) | create |  |
| [Print Label](actions/print-label.md) | create |  |
| [Print Labels](actions/print-labels.md) | create |  |
| [Replace Shipment](actions/replace-shipment.md) | update |  |

### Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracking Details](actions/get-tracking-details.md) | read |  |

