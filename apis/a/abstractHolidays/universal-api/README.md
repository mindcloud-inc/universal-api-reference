# <img src="https://images.mindcloud.co/apps/icons/abstract-api-favicon_1777394869288.png" alt="Abstract Holidays logo" width="28" height="28"> Abstract Holidays: Universal API

Retrieve public, local, religious, and other holidays for a country using Abstract's Public Holidays API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/abstractHolidays/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.abstractapi.com/api/holidays-api
- **Vendor API docs:** https://docs.abstractapi.com/api/holidays

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Holidays](actions/get-holidays.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractHolidays/actions/get-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "US"
  }
}'
```

## Actions (1)

### Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [Get Holidays](actions/get-holidays.md) | read | Retrieves holidays from Abstract Holidays for a country and date. |

