# <img src="https://images.mindcloud.co/apps/icons/opencage-icon-512_1776182633979.png" alt="OpenCage logo" width="28" height="28"> OpenCage: Universal API

OpenCage Geocoding API for forward and reverse geocoding using worldwide open data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openCage/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://opencagedata.com
- **Vendor API docs:** https://opencagedata.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Forward Geocode](actions/forward-geocode.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openCage/actions/forward-geocode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "Frauenplan 1, 99423 Weimar, Germany"
  }
}'
```

## Actions (2)

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Forward Geocode](actions/forward-geocode.md) | read | Finds location details in OpenCage by address or place name. |
| [Reverse Geocode](actions/reverse-geocode.md) | read | Retrieves location details from OpenCage by coordinates. |

