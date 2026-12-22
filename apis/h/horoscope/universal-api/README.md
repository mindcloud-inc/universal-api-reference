# <img src="https://images.mindcloud.co/apps/icons/horoscope_1785360070096.png" alt="Horoscope logo" width="28" height="28"> Horoscope: Universal API

Get daily, weekly, and monthly horoscope readings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/horoscope/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://freehoroscopeapi.com/
- **Vendor API docs:** https://freehoroscopeapi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Daily Horoscope](actions/get-daily-horoscope.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/horoscope/actions/get-daily-horoscope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sign": "aquarius"
  }
}'
```

## Actions (3)

### Horoscope

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Horoscope](actions/get-daily-horoscope.md) | read |  |
| [Get Monthly Horoscope](actions/get-monthly-horoscope.md) | read |  |
| [Get Weekly Horoscope](actions/get-weekly-horoscope.md) | read |  |

