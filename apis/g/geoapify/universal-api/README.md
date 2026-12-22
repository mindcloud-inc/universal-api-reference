# <img src="https://images.mindcloud.co/apps/icons/geoapify_1771628376584.png" alt="Geoapify Geocode logo" width="28" height="28"> Geoapify Geocode: Universal API

Search addresses, geocode locations, validate entries, and plan routes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/geoapify/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.geoapify.com/
- **Vendor API docs:** https://apidocs.geoapify.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Forward Geocoding](actions/forward-geocoding.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geoapify/actions/forward-geocoding/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Address Autocomplete](actions/address-autocomplete.md) | read | Finds address and place suggestions in Geoapify. |
| [Forward Geocoding](actions/forward-geocoding.md) | read | Finds locations in Geoapify by address. |
| [IP Geolocation](actions/ip-geolocation.md) | read | Retrieves IP geolocation data from Geoapify. |
| [Postcode List](actions/postcode-list.md) | read | Retrieves a filtered list of postcodes from Geoapify. |
| [Postcode Search](actions/postcode-search.md) | read | Finds postcodes in Geoapify by location or value. |
| [Reverse Geocoding](actions/reverse-geocoding.md) | read | Finds addresses in Geoapify by coordinates. |

