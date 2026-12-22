# <img src="https://images.mindcloud.co/apps/icons/slashdot_1776449351709.png" alt="Slashdot logo" width="28" height="28"> Slashdot: Universal API

Public RSS feeds for Slashdot stories and sections.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/slashdot/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://slashdot.org/
- **Vendor API docs:** https://news.slashdot.org/faq/feeds.shtml

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Main Feed](actions/get-main-feed.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slashdot/actions/get-main-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Feed Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ask Slashdot Feed](actions/get-ask-slashdot-feed.md) | read | Retrieves the Ask Slashdot feed. |
| [Get Developers Feed](actions/get-developers-feed.md) | read | Retrieves the Developers feed from Slashdot. |
| [Get Games Feed](actions/get-games-feed.md) | read | Retrieves the Games feed from Slashdot. |
| [Get Linux Feed](actions/get-linux-feed.md) | read | Retrieves the Linux feed from Slashdot. |
| [Get Main Feed](actions/get-main-feed.md) | read | Retrieves the main feed from Slashdot. |
| [Get Politics Feed](actions/get-politics-feed.md) | read | Retrieves the Politics feed from Slashdot. |
| [Get Your Rights Online Feed](actions/get-your-rights-online-feed.md) | read | Retrieves the Your Rights Online feed from Slashdot. |

