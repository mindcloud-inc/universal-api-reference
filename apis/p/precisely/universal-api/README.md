# <img src="https://images.mindcloud.co/apps/icons/precisely_1774373969374.png" alt="Precisely logo" width="28" height="28"> Precisely: Universal API

Geocode addresses, resolve PreciselyIDs, enrich locations, and retrieve geographic datasets like time zones, schools, speed limits, and intersections.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/precisely/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.precisely.com/precisely-apis/
- **Vendor API docs:** https://docs.precisely.com/docs/sftw/precisely-apis/main/en-us/webhelp/apis/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Typeahead Locations](actions/typeahead-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/precisely/actions/typeahead-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchText": "string"
  }
}'
```

## Actions (11)

### Intersection

| Action | Operation | Description |
| --- | --- | --- |
| [Nearest Intersection By Location](actions/nearest-intersection-by-location.md) | read | Retrieves the nearest intersection from Precisely by location. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Geocode Address (Basic)](actions/geocode-address-basic.md) | read | Retrieves geocoding candidates from Precisely for an address. |
| [Key Lookup](actions/key-lookup.md) | read | Retrieves an address from Precisely by PreciselyID or EIR code. |
| [Location By IP Address](actions/location-by-ip-address.md) | read | Retrieves location coordinates from Precisely by IP address. |
| [Reverse Geocode (Basic)](actions/reverse-geocode-basic.md) | read | Retrieves address details from Precisely for a coordinate. |
| [Typeahead Locations](actions/typeahead-locations.md) | read | Finds address suggestions in Precisely by partial location input. |

### Preciselyid

| Action | Operation | Description |
| --- | --- | --- |
| [Get PreciselyID By Address](actions/get-preciselyid-by-address.md) | read | Retrieves a PreciselyID for an address in Precisely. |

### Roadsegment

| Action | Operation | Description |
| --- | --- | --- |
| [Nearest Speed Limit](actions/nearest-speed-limit.md) | read | Retrieves the nearest speed limit from Precisely by location. |

### School

| Action | Operation | Description |
| --- | --- | --- |
| [Nearby Schools By Address](actions/nearby-schools-by-address.md) | read | Retrieves nearby schools from Precisely by address. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [Timezone By Address](actions/timezone-by-address.md) | read | Retrieves time zone details from Precisely by address. |
| [Timezone By Location](actions/timezone-by-location.md) | read | Retrieves time zone details from Precisely by location. |

