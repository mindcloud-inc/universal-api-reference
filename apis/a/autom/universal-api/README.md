# <img src="https://images.mindcloud.co/apps/icons/automn-light_1775489473749.png" alt="Autom logo" width="28" height="28"> Autom: Universal API

Developer-first scraping API for Google, Brave, Bing, and related search engines.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/autom/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.autom.dev
- **Vendor API docs:** https://docs.autom.dev/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autom/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Search Bing](actions/search-bing.md) | read | Finds Bing search results in Autom. |
| [Search Brave](actions/search-brave.md) | read | Finds Brave search results in Autom. |
| [Search Google](actions/search-google.md) | read | Finds Google search results in Autom. |
| [Search Google Autocomplete Suggestions](actions/search-google-autocomplete-suggestions.md) | read | Finds Google autocomplete suggestions in Autom. |
| [Search Google Images](actions/search-google-images.md) | read | Finds Google image results in Autom. |
| [Search Google News](actions/search-google-news.md) | read | Finds Google news results in Autom. |
| [Search Google Videos](actions/search-google-videos.md) | read | Finds Google video results in Autom. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves usage details from Autom. |

