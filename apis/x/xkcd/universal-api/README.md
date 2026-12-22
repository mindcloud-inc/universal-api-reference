# <img src="https://images.mindcloud.co/apps/icons/xkcd_1776789828198.png" alt="Xkcd logo" width="28" height="28"> Xkcd: Universal API

Access xkcd comic metadata from the official public JSON interface, including the latest comic and a specific comic by number.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xkcd/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://xkcd.com
- **Vendor API docs:** https://xkcd.com/json.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Atom Feed](actions/get-atom-feed.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-atom-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Comic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comic](actions/get-comic.md) | read | Retrieves comic metadata from Xkcd by comic number. |
| [Get Latest Comic](actions/get-latest-comic.md) | read | Retrieves the latest comic metadata from Xkcd. |

### Comic Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Atom Feed](actions/get-atom-feed.md) | read | Retrieves the Atom comic feed from Xkcd. |
| [Get RSS Feed](actions/get-rss-feed.md) | read | Retrieves the RSS comic feed from Xkcd. |

