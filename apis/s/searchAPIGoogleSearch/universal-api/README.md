# <img src="https://images.mindcloud.co/apps/icons/search-apigoogle-search_1778080917977.png" alt="SearchAPI - Google Search logo" width="28" height="28"> SearchAPI - Google Search: Universal API

Search Google in real time through SearchAPI and retrieve structured search results, supported locations, and account usage data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/searchAPIGoogleSearch/latest
- **Category:** Marketing
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.searchapi.io/
- **Vendor API docs:** https://www.searchapi.io/docs/google

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Usage](actions/get-account-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchAPIGoogleSearch/actions/get-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Google Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google](actions/search-google.md) | read | Finds Google web search results in SearchAPI. |

### Searchapi Account Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Usage](actions/get-account-usage.md) | read | Retrieves current account usage details from SearchAPI. |

### Supported Google Location

| Action | Operation | Description |
| --- | --- | --- |
| [Find Supported Locations](actions/find-supported-locations.md) | read | Finds supported Google search locations in SearchAPI. |

