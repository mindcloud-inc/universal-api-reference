# <img src="https://images.mindcloud.co/apps/icons/ship-and-co-icon_1778094575562.png" alt="Ship&Co logo" width="28" height="28"> Ship&Co: Universal API

Ship&Co is a shipping and tracking API for creating labels, managing orders, retrieving rates, registering carriers, tracking shipments, and managing fulfillment addresses and warehouses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shipCo/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.shipandco.com/en/api
- **Vendor API docs:** https://developer.shipandco.com/en/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Shipments](actions/list-shipments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipCo/actions/list-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Carrier](actions/delete-carrier.md) | delete |  |
| [List Carriers](actions/list-carriers.md) | read |  |
| [Register Carrier](actions/register-carrier.md) | create |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read |  |
| [Upload File](actions/upload-file.md) | create |  |

### Negotiated Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Negotiated Rates](actions/delete-negotiated-rates.md) | delete |  |
| [Upload Negotiated Rates](actions/upload-negotiated-rates.md) | update |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Delete Order](actions/delete-order.md) | delete |  |
| [List Orders](actions/list-orders.md) | read |  |

### Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Rates](actions/list-rates.md) | read |  |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create |  |
| [Delete Shipment](actions/delete-shipment.md) | delete |  |
| [Get Shipment](actions/get-shipment.md) | read |  |
| [List Shipments](actions/list-shipments.md) | read |  |

### Shipping Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Addresses](actions/list-shipping-addresses.md) | read |  |
| [Register Shipping Address](actions/register-shipping-address.md) | create |  |

### Sub User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sub User](actions/delete-sub-user.md) | delete |  |
| [Get Sub User](actions/get-sub-user.md) | read |  |
| [List Sub Users](actions/list-sub-users.md) | read |  |
| [Register Sub User](actions/register-sub-user.md) | create |  |

### Sub User Token

| Action | Operation | Description |
| --- | --- | --- |
| [Regenerate Sub User API Token](actions/regenerate-sub-user-api-token.md) | update |  |

### Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracking](actions/get-tracking.md) | read |  |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read |  |
| [Register Warehouse](actions/register-warehouse.md) | create |  |

