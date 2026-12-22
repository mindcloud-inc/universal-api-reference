# <img src="https://images.mindcloud.co/apps/icons/scrapi_1776455840414.png" alt="Scrapi logo" width="28" height="28"> Scrapi: Universal API

Web scraping API with GET/POST scrape endpoints, proxies, browser automation, and callback support.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapi/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scrapi.tech
- **Vendor API docs:** https://scrapi.tech/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapi/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves the current API credit balance from Scrapi. |

### City

| Action | Operation | Description |
| --- | --- | --- |
| [List Country Cities](actions/list-country-cities.md) | read | Retrieves supported proxy cities for a country from Scrapi. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves supported proxy countries from Scrapi. |

### Scrape Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scrape Status](actions/get-scrape-status.md) | read | Retrieves a Scrapi scrape status by callback reference. |
| [Scrape Website](actions/scrape-website.md) | create | Creates a website scrape job in Scrapi. |

