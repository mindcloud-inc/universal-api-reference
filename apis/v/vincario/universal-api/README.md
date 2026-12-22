# <img src="https://images.mindcloud.co/apps/icons/vincario_1774460259444.png" alt="Vincario logo" width="28" height="28"> Vincario: Universal API

Decode VINs, check theft status, and estimate vehicle values

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vincario/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vincario.com/
- **Vendor API docs:** https://vincario.com/api-docs/3.2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vincario/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read |  |

### Oem Vin Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [OEM VIN Lookup](actions/oem-vin-lookup.md) | read |  |

### Stolen Check

| Action | Operation | Description |
| --- | --- | --- |
| [Stolen Check](actions/stolen-check.md) | read |  |

### Value Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Body Types](actions/list-body-types.md) | read |  |
| [List Colors](actions/list-colors.md) | read |  |
| [List Drive Types](actions/list-drive-types.md) | read |  |
| [List Fuel Types](actions/list-fuel-types.md) | read |  |
| [List Makes](actions/list-makes.md) | read |  |
| [List Models](actions/list-models.md) | read |  |
| [List Product Types](actions/list-product-types.md) | read |  |
| [List Transmission Types](actions/list-transmission-types.md) | read |  |
| [List Vehicles](actions/list-vehicles.md) | read |  |

### Vehicle Market Value

| Action | Operation | Description |
| --- | --- | --- |
| [Vehicle Market Value](actions/vehicle-market-value.md) | read |  |

### Vin Decoder

| Action | Operation | Description |
| --- | --- | --- |
| [VIN Decode](actions/vin-decode.md) | read |  |
| [VIN Decode Info](actions/vin-decode-info.md) | read |  |

