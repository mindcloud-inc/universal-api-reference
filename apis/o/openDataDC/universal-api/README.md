# <img src="https://images.mindcloud.co/apps/icons/open-data-dc-icon_1776706568658.png" alt="Open Data DC logo" width="28" height="28"> Open Data DC: Universal API

Access DC Master Address Repository geocoding, reverse geocoding, autocomplete, SSL, unit, and zone lookup endpoints from the MAR 2 Open Data DC API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openDataDC/latest
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://opendata.dc.gov/
- **Vendor API docs:** https://datagate.dc.gov/mar/open/swagger/v2.2/swagger.json

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Location By Address](actions/get-location-by-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/get-location-by-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

## Actions (34)

### Autocomplete

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Address](actions/autocomplete-address.md) | read |  |
| [Autocomplete Address From Body](actions/autocomplete-address-from-body.md) | read |  |
| [Autocomplete Address With POST](actions/autocomplete-address-with-post.md) | read |  |

### Batch Geocoding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location Batch](actions/create-location-batch.md) | create |  |
| [Create Location Batch With Path Options](actions/create-location-batch-with-path-options.md) | create |  |
| [Get Location Batch](actions/get-location-batch.md) | read |  |
| [Get Location Batch With Query Options](actions/get-location-batch-with-query-options.md) | read |  |

### Geocoding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location By Address And Zones From Body](actions/create-location-by-address-and-zones-from-body.md) | create |  |
| [Create Location By Address From Body](actions/create-location-by-address-from-body.md) | create |  |
| [Create Location By Address With Zones](actions/create-location-by-address-with-zones.md) | create |  |
| [Get Location By Address](actions/get-location-by-address.md) | read |  |
| [Get Location By Address With Zones](actions/get-location-by-address-with-zones.md) | read |  |

### Reverse Geocoding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Locations By Coordinates](actions/create-locations-by-coordinates.md) | create |  |
| [Create Locations By Coordinates From Body](actions/create-locations-by-coordinates-from-body.md) | create |  |
| [Create Locations By Coordinates With Zones](actions/create-locations-by-coordinates-with-zones.md) | create |  |
| [Create Nearest Locations By Coordinates](actions/create-nearest-locations-by-coordinates.md) | create |  |
| [Create Nearest Locations By Coordinates With Count](actions/create-nearest-locations-by-coordinates-with-count.md) | create |  |
| [Create Nearest Locations From Body](actions/create-nearest-locations-from-body.md) | create |  |
| [Get Locations By Coordinates](actions/get-locations-by-coordinates.md) | read |  |
| [Get Locations By Coordinates With Zones](actions/get-locations-by-coordinates-with-zones.md) | read |  |
| [Get Nearest Locations By Coordinates](actions/get-nearest-locations-by-coordinates.md) | read |  |
| [Get Nearest Locations By Coordinates With Count](actions/get-nearest-locations-by-coordinates-with-count.md) | read |  |

### Ssl

| Action | Operation | Description |
| --- | --- | --- |
| [Create SSL Lookup](actions/create-ssl-lookup.md) | create |  |
| [Create SSL Lookup By Identifier](actions/create-ssl-lookup-by-identifier.md) | create |  |
| [Get SSL By Identifier](actions/get-ssl-by-identifier.md) | read |  |
| [Search SSLs](actions/search-ssls.md) | read |  |

### Unit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Unit Lookup](actions/create-unit-lookup.md) | create |  |
| [Create Units Lookup By MAR ID](actions/create-units-lookup-by-mar-id.md) | create |  |
| [Create Units Lookup By MAR ID And Type](actions/create-units-lookup-by-mar-id-and-type.md) | create |  |
| [Get Units By MAR ID](actions/get-units-by-mar-id.md) | read |  |
| [Get Units By MAR ID And Type](actions/get-units-by-mar-id-and-type.md) | read |  |
| [Search Units](actions/search-units.md) | read |  |

### Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Zone Lookup](actions/create-zone-lookup.md) | create |  |
| [Get Zone](actions/get-zone.md) | read |  |

