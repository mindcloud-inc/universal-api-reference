# <img src="https://images.mindcloud.co/apps/icons/easy-post_1776100177828.png" alt="EasyPost logo" width="28" height="28"> EasyPost: Universal API

EasyPost provides shipping APIs for rates, labels, tracking, customs, pickups, batches, refunds, and related shipping operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyPost/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.easypost.com
- **Vendor API docs:** https://docs.easypost.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Shipments](actions/list-shipments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/list-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address](actions/create-address.md) | create | Creates a new address in EasyPost. |
| [Create And Verify Address](actions/create-and-verify-address.md) | create | Creates and verifies a new address in EasyPost. |
| [Get Address](actions/get-address.md) | read | Retrieves details for an address from EasyPost. |
| [List Addresses](actions/list-addresses.md) | read | Retrieves a list of addresses from EasyPost. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Add Shipments To Batch](actions/add-shipments-to-batch.md) | update | Adds shipments to an existing batch in EasyPost. |
| [Buy Batch](actions/buy-batch.md) | update | Purchases an existing batch in EasyPost. |
| [Create Batch](actions/create-batch.md) | create | Creates a new batch in EasyPost. |
| [Get Batch](actions/get-batch.md) | read | Retrieves details for a batch from EasyPost. |
| [List Batches](actions/list-batches.md) | read | Retrieves a list of batches from EasyPost. |
| [Remove Shipments From Batch](actions/remove-shipments-from-batch.md) | update | Removes shipments from an existing batch in EasyPost. |

### Batch Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Label](actions/create-batch-label.md) | update | Creates a label for an existing batch in EasyPost. |

### Batch Scan Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Scan Form](actions/create-batch-scan-form.md) | update | Creates a scan form for an existing batch in EasyPost. |

### Customs Info

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customs Info](actions/create-customs-info.md) | create | Creates new customs info in EasyPost. |
| [Get Customs Info](actions/get-customs-info.md) | read | Retrieves details for customs info from EasyPost. |

### Customs Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customs Item](actions/create-customs-item.md) | create | Creates a new customs item in EasyPost. |
| [Get Customs Item](actions/get-customs-item.md) | read | Retrieves details for a customs item from EasyPost. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Buy Order](actions/buy-order.md) | update | Purchases an existing order in EasyPost. |
| [Create Order](actions/create-order.md) | create | Creates a new order in EasyPost. |
| [Get Order](actions/get-order.md) | read | Retrieves details for an order from EasyPost. |

### Parcel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Parcel](actions/create-parcel.md) | create | Creates a new parcel in EasyPost. |
| [Get Parcel](actions/get-parcel.md) | read | Retrieves details for a parcel from EasyPost. |

### Pickup

| Action | Operation | Description |
| --- | --- | --- |
| [Buy Pickup](actions/buy-pickup.md) | update | Purchases an existing pickup in EasyPost. |
| [Cancel Pickup](actions/cancel-pickup.md) | update | Cancels an existing pickup in EasyPost. |
| [Create Pickup](actions/create-pickup.md) | create | Creates a new pickup in EasyPost. |
| [Get Pickup](actions/get-pickup.md) | read | Retrieves details for a pickup from EasyPost. |
| [List Pickups](actions/list-pickups.md) | read | Retrieves a list of pickups from EasyPost. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a new refund in EasyPost. |
| [Get Refund](actions/get-refund.md) | read | Retrieves details for a refund from EasyPost. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves a list of refunds from EasyPost. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Buy Shipment](actions/buy-shipment.md) | update | Purchases an existing shipment in EasyPost. |
| [Create Shipment](actions/create-shipment.md) | create | Creates a new shipment in EasyPost. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves details for a shipment from EasyPost. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves a list of shipments from EasyPost. |

### Shipment Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment Form](actions/create-shipment-form.md) | create | Creates a new shipment form in EasyPost. |

### Shipment Insurance

| Action | Operation | Description |
| --- | --- | --- |
| [Insure Shipment](actions/insure-shipment.md) | update | Creates shipping insurance for a shipment in EasyPost. |

### Shipment Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment Label](actions/get-shipment-label.md) | read | Retrieves a label for a shipment from EasyPost. |

### Shipment Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Rerate Shipment](actions/rerate-shipment.md) | update | Refreshes rates for an existing shipment in EasyPost. |

### Tracker

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tracker](actions/create-tracker.md) | create | Creates a new tracker in EasyPost. |
| [Get Tracker](actions/get-tracker.md) | read | Retrieves details for a tracker from EasyPost. |
| [List Trackers](actions/list-trackers.md) | read | Retrieves a list of trackers from EasyPost. |

