# <img src="https://images.mindcloud.co/apps/icons/got-quotes_1785426341181.png" alt="GoT Quotes logo" width="28" height="28"> GoT Quotes: Universal API

Read fan-maintained Game of Thrones quotes and related character and house reference data. Use quote content only in ways that respect applicable franchise rights.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goTQuotes/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Character](actions/get-character.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTQuotes/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

## Actions (8)

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character](actions/get-character.md) | read |  |
| [List Characters](actions/list-characters.md) | read |  |

### House

| Action | Operation | Description |
| --- | --- | --- |
| [Get House](actions/get-house.md) | read |  |
| [List Houses](actions/list-houses.md) | read |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Quote](actions/get-random-quote.md) | read |  |
| [Get Random Quote by Character](actions/get-random-quote-by-character.md) | read |  |
| [Get Random Quotes](actions/get-random-quotes.md) | read |  |
| [Get Random Quotes by Character](actions/get-random-quotes-by-character.md) | read |  |

