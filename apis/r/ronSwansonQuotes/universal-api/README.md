# <img src="https://images.mindcloud.co/apps/icons/ron-swanson-quotes_1777487475615.png" alt="Ron Swanson Quotes logo" width="28" height="28"> Ron Swanson Quotes: Universal API

Public REST API for retrieving random Ron Swanson quotes, multiple quotes, and case-insensitive quote search results from the archived jamesseanwright/ron-swanson-quotes project.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ronSwansonQuotes/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://github.com/jamesseanwright/ron-swanson-quotes
- **Vendor API docs:** https://github.com/jamesseanwright/ron-swanson-quotes

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Quotes](actions/get-quotes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ronSwansonQuotes/actions/get-quotes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "count": "2"
  }
}'
```

## Actions (3)

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quotes](actions/get-quotes.md) | read | Retrieves multiple Ron Swanson quotes. |
| [Get Random Quote](actions/get-random-quote.md) | read | Retrieves a random Ron Swanson quote. |
| [Search Quotes](actions/search-quotes.md) | read | Finds Ron Swanson quotes by search term. |

