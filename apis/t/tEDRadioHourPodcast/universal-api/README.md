# <img src="https://images.mindcloud.co/apps/icons/t-edradio-hour-podcast_1776454017770.png" alt="TED Radio Hour Podcast logo" width="28" height="28"> TED Radio Hour Podcast: Universal API

Browse TED Radio Hour episodes and podcast metadata from NPR

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tEDRadioHourPodcast/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.npr.org/podcasts/510298/ted-radio-hour
- **Vendor API docs:** https://www.npr.org/podcasts/510298/ted-radio-hour

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Episodes](actions/list-episodes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tEDRadioHourPodcast/actions/list-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Episodes

| Action | Operation | Description |
| --- | --- | --- |
| [List Episodes](actions/list-episodes.md) | read | Retrieves episodes from the TED Radio Hour Podcast. |

