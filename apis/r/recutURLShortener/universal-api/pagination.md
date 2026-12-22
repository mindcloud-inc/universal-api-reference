# Recut URL Shortener Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Recut URL Shortener expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/list-branded-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Recut URL Shortener actions that support pagination

- [List Branded Domains](actions/list-branded-domains.md)
- [List Campaigns](actions/list-campaigns.md)
- [List Channel Items](actions/list-channel-items.md)
- [List Channels](actions/list-channels.md)
- [List CTA Overlays](actions/list-cta-overlays.md)
- [List Custom Splash](actions/list-custom-splash.md)
- [List Files](actions/list-files.md)
- [List Links](actions/list-links.md)
- [List Pixels](actions/list-pixels.md)
- [List QR Codes](actions/list-qr-codes.md)
