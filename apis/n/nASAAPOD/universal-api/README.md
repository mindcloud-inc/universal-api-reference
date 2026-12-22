# <img src="https://images.mindcloud.co/apps/icons/nasa-apod_1785426386813.png" alt="NASA APOD logo" width="28" height="28"> NASA APOD: Universal API

Browse astronomy pictures with NASA APOD metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nASAAPOD/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://apod.nasa.gov/apod/
- **Vendor API docs:** https://api.nasa.gov/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get APOD Date Range](actions/get-apod-date-range.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nASAAPOD/actions/get-apod-date-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start_date": "2026-05-07T12:00:00.000Z"
  }
}'
```

## Actions (3)

### Astronomy Picture

| Action | Operation | Description |
| --- | --- | --- |
| [Get Astronomy Picture of the Day](actions/get-astronomy-picture-of-the-day.md) | read |  |

### Astronomy Pictures

| Action | Operation | Description |
| --- | --- | --- |
| [Get APOD Date Range](actions/get-apod-date-range.md) | read |  |
| [Get Random APODs](actions/get-random-apods.md) | read |  |

