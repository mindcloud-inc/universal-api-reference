# <img src="https://images.mindcloud.co/apps/icons/planet-money-podcast_1776452428130.png" alt="Planet Money Podcast logo" width="28" height="28"> Planet Money Podcast: Universal API

Read the public Planet Money podcast feed, archive pages, episode pages, transcripts, and embed pages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/planetMoneyPodcast/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.npr.org/podcasts/510289/planet-money
- **Vendor API docs:** https://www.npr.org/podcasts/510289/planet-money

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get About Page](actions/get-about-page.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planetMoneyPodcast/actions/get-about-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get About Page](actions/get-about-page.md) | read | Retrieves NPR's About Planet Money page. |
| [Get Episode Embed Player](actions/get-episode-embed-player.md) | read | Retrieves the NPR embed player page for a Planet Money episode. |
| [Get Episode Transcript](actions/get-episode-transcript.md) | read | Retrieves a Planet Money episode transcript page from NPR. |
| [Get Podcast Episode Page](actions/get-podcast-episode-page.md) | read | Retrieves a Planet Money episode page from NPR. |
| [Get Podcast Show Page](actions/get-podcast-show-page.md) | read | Retrieves the Planet Money show page from NPR. |
| [List Podcast Archive](actions/list-podcast-archive.md) | read | Retrieves older Planet Money episode listings from NPR. |
| [List Recent Episodes](actions/list-recent-episodes.md) | read | Retrieves the latest Planet Money episodes from the NPR RSS feed. |

