# <img src="https://images.mindcloud.co/apps/icons/shorten-rest_1774546490823.png" alt="Shorten.REST logo" width="28" height="28"> Shorten.REST: Universal API

Create and manage shortened URLs, destination rules, metatags, snippets, and click data in Shorten.REST.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shortenREST/latest
- **Category:** Marketing
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shorten.rest/
- **Vendor API docs:** https://docs.shorten.rest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Aliases by Domain](actions/list-aliases-by-domain.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortenREST/actions/list-aliases-by-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alias](actions/create-alias.md) | create | Creates a new alias in Shorten.REST. |
| [Delete Alias](actions/delete-alias.md) | delete | Deletes an existing alias from Shorten.REST. |
| [Get Alias](actions/get-alias.md) | read | Retrieves alias details from Shorten.REST by alias and domain. |
| [List Aliases by Domain](actions/list-aliases-by-domain.md) | read | Retrieves aliases from Shorten.REST for a specific domain. |
| [Update Alias](actions/update-alias.md) | update | Updates an existing alias in Shorten.REST. |

### Click

| Action | Operation | Description |
| --- | --- | --- |
| [List Clicks](actions/list-clicks.md) | read | Retrieves raw click data from Shorten.REST. |

