# <img src="https://images.mindcloud.co/apps/icons/google-maps-icon_1782393644234.png" alt="Google Maps logo" width="28" height="28"> Google Maps: Universal API

Google Maps through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleMaps/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Geocode Address](actions/geocode-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleMaps/actions/geocode-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Address](actions/validate-address.md) | create | Validates an Address |

### Geocoding

| Action | Operation | Description |
| --- | --- | --- |
| [Geocode Address](actions/geocode-address.md) | read |  |

### Route Matrix

| Action | Operation | Description |
| --- | --- | --- |
| [Get Route Matrix](actions/get-route-matrix.md) | read |  |

