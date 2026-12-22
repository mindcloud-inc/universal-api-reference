# <img src="https://images.mindcloud.co/apps/icons/cropped-parklio-logo-1-32x32_1777051475451.png" alt="Parklio logo" width="28" height="28"> Parklio: Universal API

Manage parking lots, products, access, and occupancy data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/parklio/latest
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://parklio.com
- **Vendor API docs:** https://docs.parklio.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parklio/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Key Logs](actions/list-key-logs.md) | read | Retrieves key logs from Parklio. |

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Errors](actions/list-product-errors.md) | read | Retrieves product errors from Parklio. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Retrieves devices from Parklio. |
| [List Gates](actions/list-gates.md) | read | Retrieves gates from Parklio. |
| [List Gateways](actions/list-gateways.md) | read | Retrieves gateways from Parklio. |
| [List Terminals](actions/list-terminals.md) | read | Retrieves terminals from Parklio. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Lot Entries](actions/list-lot-entries.md) | read | Retrieves lot entries from Parklio. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Parklio. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lot](actions/get-lot.md) | read | Retrieves a lot from Parklio. |
| [Get Zone](actions/get-zone.md) | read | Retrieves a zone from Parklio. |
| [List Lots](actions/list-lots.md) | read | Retrieves lots from Parklio. |
| [List Parking Places](actions/list-parking-places.md) | read | Retrieves parking places from Parklio. |
| [List Zones](actions/list-zones.md) | read | Retrieves zones from Parklio. |
| [Update Lot Description](actions/update-lot-description.md) | update | Updates a lot description in Parklio. |
| [Update Zone Description](actions/update-zone-description.md) | update | Updates a zone description in Parklio. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from Parklio. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Product Counts](actions/get-account-product-counts.md) | read | Retrieves account product counts from Parklio. |
| [List QR Codes](actions/list-qr-codes.md) | read | Retrieves QR codes from Parklio. |
| [List Tariffs](actions/list-tariffs.md) | read | Retrieves tariffs from Parklio. |
| [List Weblinks](actions/list-weblinks.md) | read | Retrieves weblinks from Parklio. |

