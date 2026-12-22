# <img src="https://images.mindcloud.co/apps/icons/wbm-icon_1777579394727.png" alt="Wayback Machine logo" width="28" height="28"> Wayback Machine: Universal API

Find and inspect archived web page captures

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/waybackMachine/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://web.archive.org/
- **Vendor API docs:** https://archive.org/help/wayback_api.php

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check URL Availability](actions/check-url-availability.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waybackMachine/actions/check-url-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (6)

### Archived Snapshot Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check URL Availability](actions/check-url-availability.md) | read | Retrieves archived snapshot availability for a URL in Wayback Machine. |
| [Get Closest Capture By Timestamp](actions/get-closest-capture-by-timestamp.md) | read | Retrieves the closest archived capture to a timestamp in Wayback Machine. |

### Cdx Capture

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest CDX Capture](actions/get-latest-cdx-capture.md) | read | Retrieves the latest archived capture from the Wayback Machine CDX index. |
| [Get Oldest CDX Capture](actions/get-oldest-cdx-capture.md) | read | Retrieves the oldest archived capture from the Wayback Machine CDX index. |
| [Search CDX Captures](actions/search-cdx-captures.md) | read | Finds archived captures in the Wayback Machine CDX index. |

### Cdx Page Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get CDX Page Count](actions/get-cdx-page-count.md) | read | Retrieves the CDX result page count for a Wayback query. |

