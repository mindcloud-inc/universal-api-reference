# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785429404139.png" alt="Shibe.online logo" width="28" height="28"> Shibe.online: Universal API

Get random Shiba Inu, cat, and bird image results from Shibe.online.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shibeonline/latest
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shibe.online/
- **Vendor API docs:** https://shibe.online/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Bird Images](actions/get-random-bird-images.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shibeonline/actions/get-random-bird-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Bird Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Bird Images](actions/get-random-bird-images.md) | read |  |

### Cat Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Cat Images](actions/get-random-cat-images.md) | read |  |

### Shibe Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Shibe Images](actions/get-random-shibe-images.md) | read |  |

