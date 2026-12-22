# <img src="https://images.mindcloud.co/apps/icons/track-your-socials_1774389538101.png" alt="TrackYourSocials logo" width="28" height="28"> TrackYourSocials: Universal API

Unified social media analytics API that returns standardized engagement metrics and recent post data across major social platforms.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trackYourSocials/latest
- **Category:** Marketing / Social Media
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trackyoursocials.com
- **Vendor API docs:** https://trackyoursocials.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Post Analytics](actions/get-post-analytics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/get-post-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaLink": "https://instagram.com/p/ABC123"
  }
}'
```

## Actions (3)

### Social Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post Analytics](actions/get-post-analytics.md) | read | Retrieves engagement metrics for a social media post from TrackYourSocials. |
| [List Last N Posts](actions/list-last-n-posts.md) | read | Retrieves the last N posts from a social profile in TrackYourSocials. |
| [List Previous Day Posts](actions/list-previous-day-posts.md) | read | Retrieves yesterday's posts from a social media channel in TrackYourSocials. |

