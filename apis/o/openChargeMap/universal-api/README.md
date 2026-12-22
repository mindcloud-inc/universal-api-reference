# <img src="https://images.mindcloud.co/apps/icons/open-charge-map_1777563262207.png" alt="Open Charge Map logo" width="28" height="28"> Open Charge Map: Universal API

Find and inspect electric vehicle charging location data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openChargeMap/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openchargemap.org
- **Vendor API docs:** https://www.openchargemap.org/develop/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Core Reference Data](actions/get-core-reference-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/get-core-reference-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Charging Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Charging Location By ID](actions/get-charging-location-by-id.md) | read |  |
| [List Charging Locations Along Route](actions/list-charging-locations-along-route.md) | read |  |
| [List Charging Locations By Country Code](actions/list-charging-locations-by-country-code.md) | read |  |
| [List Charging Locations By Country ID](actions/list-charging-locations-by-country-id.md) | read |  |
| [List Charging Locations In Bounding Box](actions/list-charging-locations-in-bounding-box.md) | read |  |
| [List Charging Locations In Polygon](actions/list-charging-locations-in-polygon.md) | read |  |
| [List Locations After ID](actions/list-locations-after-id.md) | read |  |
| [List Locations By Connection Type](actions/list-locations-by-connection-type.md) | read |  |
| [List Locations By Data Provider](actions/list-locations-by-data-provider.md) | read |  |
| [List Locations By Operator](actions/list-locations-by-operator.md) | read |  |
| [List Locations By Status Type](actions/list-locations-by-status-type.md) | read |  |
| [List Locations By Usage Type](actions/list-locations-by-usage-type.md) | read |  |
| [List Locations With Comments](actions/list-locations-with-comments.md) | read |  |
| [List Nearby Charging Locations](actions/list-nearby-charging-locations.md) | read |  |
| [List Open Data Locations](actions/list-open-data-locations.md) | read |  |
| [List Recently Modified Locations](actions/list-recently-modified-locations.md) | read |  |
| [Search Charging Locations](actions/search-charging-locations.md) | read |  |

### Openapi Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Get OpenAPI Definition](actions/get-open-api-definition.md) | read |  |

### Reference Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Core Reference Data](actions/get-core-reference-data.md) | read |  |
| [Get Reference Data By Country ID](actions/get-reference-data-by-country-id.md) | read |  |

