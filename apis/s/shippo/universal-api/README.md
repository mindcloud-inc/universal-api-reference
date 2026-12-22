# <img src="https://images.mindcloud.co/apps/icons/images_1782734349151.png" alt="Shippo - Legacy logo" width="28" height="28"> Shippo - Legacy: Universal API

Multi-carrier shipping and label API for addresses, parcels, shipments, labels, tracking, refunds, orders, and carrier accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shippo/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://goshippo.com/
- **Vendor API docs:** https://docs.goshippo.com/shippoapi/public-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Carrier Accounts](actions/list-carrier-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippo/actions/list-carrier-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Addresses](actions/list-addresses.md) | read | Retrieves saved shipping addresses from Shippo. |

### Carrier Parcel Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List All Carrier Parcel Templates](actions/list-all-carrier-parcel-templates.md) | read | Retrieves carrier parcel templates from Shippo. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Insta Label](actions/create-insta-label.md) | create | Creates a shipping label in one Shippo API call. |
| [Create Label with Rate ID](actions/create-label-with-rate-id.md) | create | Creates a shipping label in Shippo from a rate ID. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves existing shipping labels from Shippo. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a refund for a Shippo shipping label. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create | Creates a new shipment in Shippo. |

### Shipping Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [List Carrier Accounts](actions/list-carrier-accounts.md) | read | Retrieves carrier accounts connected to your Shippo account. |

