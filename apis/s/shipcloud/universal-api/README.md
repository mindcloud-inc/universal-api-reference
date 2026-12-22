# <img src="https://images.mindcloud.co/apps/icons/shipcloud-1_1777385404155.png" alt="Shipcloud logo" width="28" height="28"> Shipcloud: Universal API

Create shipments, manifests, pickup requests, trackers, addresses, orders, shipment documents, and webhooks in Shipcloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shipcloud/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shipcloud.io/
- **Vendor API docs:** https://developers.shipcloud.io/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address](actions/create-address.md) | create | Creates a new address in Shipcloud. |
| [Get Address](actions/get-address.md) | read | Retrieves an address from Shipcloud by ID. |
| [Get Default Returns Address](actions/get-default-returns-address.md) | read | Retrieves the default returns address from Shipcloud. |
| [Get Default Shipping Address](actions/get-default-shipping-address.md) | read | Retrieves the default shipping address from Shipcloud. |
| [Get Invoice Address](actions/get-invoice-address.md) | read | Retrieves the invoice address from Shipcloud. |
| [List Addresses](actions/list-addresses.md) | read | Retrieves addresses from Shipcloud. |

### Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [List Carriers](actions/list-carriers.md) | read | Retrieves carriers from Shipcloud. |

### Manifest

| Action | Operation | Description |
| --- | --- | --- |
| [Create Manifest](actions/create-manifest.md) | create | Creates a new manifest in Shipcloud. |
| [Get Manifest](actions/get-manifest.md) | read | Retrieves a manifest from Shipcloud by ID. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Shipcloud. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Shipcloud by ID. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Shipcloud. |

### Pickup Dropoff Location

| Action | Operation | Description |
| --- | --- | --- |
| [Search Pickup Dropoff Locations](actions/search-pickup-dropoff-locations.md) | read | Finds pickup dropoff locations in Shipcloud. |

### Pickup Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pickup Request](actions/create-pickup-request.md) | create | Creates a new pickup request in Shipcloud. |
| [Get Pickup Request](actions/get-pickup-request.md) | read | Retrieves a pickup request from Shipcloud by ID. |
| [List Pickup Requests](actions/list-pickup-requests.md) | read | Retrieves pickup requests from Shipcloud. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create | Creates a new shipment in Shipcloud. |
| [Delete Shipment](actions/delete-shipment.md) | delete | Deletes an existing shipment from Shipcloud. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from Shipcloud by ID. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Shipcloud. |
| [Update Shipment](actions/update-shipment.md) | update | Updates an existing shipment in Shipcloud. |

### Shipment Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment Document](actions/create-shipment-document.md) | create | Creates a new shipment document in Shipcloud. |
| [Get Shipment Document](actions/get-shipment-document.md) | read | Retrieves a shipment document from Shipcloud by ID. |
| [List Shipment Documents](actions/list-shipment-documents.md) | read | Retrieves shipment documents from Shipcloud. |

### Shipment Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment Quote](actions/create-shipment-quote.md) | create | Creates a new shipment quote in Shipcloud. |

### Tracker

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tracker](actions/create-tracker.md) | create | Creates a new tracker in Shipcloud. |
| [Get Tracker](actions/get-tracker.md) | read | Retrieves a tracker from Shipcloud by ID. |
| [List Trackers](actions/list-trackers.md) | read | Retrieves trackers from Shipcloud. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Shipcloud. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Shipcloud. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Shipcloud. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Shipcloud by ID. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Shipcloud. |

