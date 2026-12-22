# <img src="https://images.mindcloud.co/apps/icons/sendbox-icon-square_1776455533473.png" alt="SendBox logo" width="28" height="28"> SendBox: Universal API

SendBox shipping and payments API for shipment quotes, shipment creation, tracking, saved addresses, payment profile, and virtual account access.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendBox/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sendbox.co
- **Vendor API docs:** https://docs.sendbox.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Saved Addresses](actions/list-saved-addresses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/list-saved-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Saved Addresses](actions/list-saved-addresses.md) | read |  |

### Landed Cost Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Landed Cost](actions/calculate-landed-cost.md) | read |  |

### Payment Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Profile](actions/get-payment-profile.md) | read |  |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create |  |
| [Get Shipment](actions/get-shipment.md) | read |  |
| [List Shipments](actions/list-shipments.md) | read |  |

### Shipment Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Track Shipment](actions/track-shipment.md) | read |  |

### Shipping Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Request Shipping Quotes](actions/request-shipping-quotes.md) | read |  |

### Virtual Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Virtual Accounts](actions/list-virtual-accounts.md) | read |  |

