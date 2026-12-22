# <img src="https://images.mindcloud.co/apps/icons/nasa-logo-large_1776350566506.jpeg" alt="APOD logo" width="28" height="28"> APOD: Universal API

Retrieve NASA astronomy images and metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aPOD/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://apod.nasa.gov/apod/astropix.html
- **Vendor API docs:** https://api.nasa.gov/#apod

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Today's Astronomy Picture](actions/get-todays-astronomy-picture.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPOD/actions/get-todays-astronomy-picture/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Astronomy Picture

| Action | Operation | Description |
| --- | --- | --- |
| [Get Astronomy Picture by Date](actions/get-astronomy-picture-by-date.md) | read | Retrieves an APOD entry from NASA by date. |
| [Get Random Astronomy Pictures](actions/get-random-astronomy-pictures.md) | read | Retrieves random APOD entries from NASA. |
| [Get Today's Astronomy Picture](actions/get-todays-astronomy-picture.md) | read | Retrieves today's APOD entry from NASA. |
| [List Astronomy Pictures by Date Range](actions/list-astronomy-pictures-by-date-range.md) | read | Retrieves APOD entries from NASA by date range. |

