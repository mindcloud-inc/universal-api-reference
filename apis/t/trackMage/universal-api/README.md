# <img src="https://images.mindcloud.co/apps/icons/images-4_1774373670679.png" alt="TrackMage logo" width="28" height="28"> TrackMage: Universal API

TrackMage helps teams manage workspaces, orders, shipments, shipment items, products, product variants, and workflows through a REST API delivered as JSON and LD+JSON over HTTPS.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trackMage/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trackmage.com
- **Vendor API docs:** https://docs.trackmage.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackMage/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipment Checkpoints](actions/list-shipment-checkpoints.md) | read | Retrieves shipment checkpoints for a shipment in TrackMage. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in TrackMage. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from TrackMage. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from your TrackMage account. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from your TrackMage account. |
| [Lookup Order](actions/lookup-order.md) | read | Finds an order in TrackMage by search criteria. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in TrackMage. |

### Order Line

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Items For Order](actions/list-order-items-for-order.md) | read | Retrieves order items for an order in TrackMage. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in TrackMage. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from TrackMage. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from your TrackMage account. |
| [List Products](actions/list-products.md) | read | Retrieves products from your TrackMage account. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in TrackMage. |

### Product Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Variant](actions/create-product-variant.md) | create | Creates a new product variant in TrackMage. |
| [Delete Product Variant](actions/delete-product-variant.md) | delete | Deletes an existing product variant from TrackMage. |
| [Get Product Variant](actions/get-product-variant.md) | read | Retrieves a product variant from TrackMage. |
| [List Product Variants](actions/list-product-variants.md) | read | Retrieves product variants from your TrackMage account. |
| [Update Product Variant](actions/update-product-variant.md) | update | Updates an existing product variant in TrackMage. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create | Creates a new shipment in TrackMage. |
| [Delete Shipment](actions/delete-shipment.md) | delete | Deletes an existing shipment from TrackMage. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from your TrackMage account. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from your TrackMage account. |
| [Lookup Shipment](actions/lookup-shipment.md) | read | Finds a shipment in TrackMage by search criteria. |
| [Merge Shipments](actions/merge-shipments.md) | update | Merges shipments into one shipment in TrackMage. |
| [Update Shipment](actions/update-shipment.md) | update | Updates an existing shipment in TrackMage. |

### Shipment Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment Item](actions/create-shipment-item.md) | create | Creates a new shipment item in TrackMage. |
| [Delete Shipment Item](actions/delete-shipment-item.md) | delete | Deletes an existing shipment item from TrackMage. |
| [Get Shipment Item](actions/get-shipment-item.md) | read | Retrieves a shipment item from TrackMage. |
| [List Shipment Items](actions/list-shipment-items.md) | read | Retrieves shipment items from your TrackMage account. |
| [List Shipment Items For Shipment](actions/list-shipment-items-for-shipment.md) | read | Retrieves shipment items for a shipment in TrackMage. |
| [Update Shipment Item](actions/update-shipment-item.md) | update | Updates an existing shipment item in TrackMage. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in TrackMage. |
| [Execute Workflow](actions/execute-workflow.md) | update | Executes a workflow in your TrackMage account. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from your TrackMage account. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from your TrackMage account. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in TrackMage. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from TrackMage. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from your TrackMage account. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from your TrackMage account. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in TrackMage. |

