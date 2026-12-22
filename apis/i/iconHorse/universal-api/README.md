# <img src="https://images.mindcloud.co/apps/icons/icon-horse_1777394568066.png" alt="Icon Horse logo" width="28" height="28"> Icon Horse: Universal API

Fetch and display website favicons with fallbacks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iconHorse/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://icon.horse/
- **Vendor API docs:** https://icon.horse/usage

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Icon](actions/get-icon.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iconHorse/actions/get-icon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hostname": "github.com"
  }
}'
```

## Actions (3)

### Icon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Icon](actions/get-icon.md) | read | Retrieves a website icon from Icon Horse by hostname. |
| [Get Icon by Email](actions/get-icon-by-email.md) | read | Retrieves a website icon from Icon Horse by email. |
| [Get Icon by URI](actions/get-icon-by-uri.md) | read | Retrieves a website icon from Icon Horse by URI. |

