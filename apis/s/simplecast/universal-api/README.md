# <img src="https://images.mindcloud.co/apps/icons/simplecast-icon_1776710136098.png" alt="Simplecast logo" width="28" height="28"> Simplecast: Universal API

Simplecast is a podcast hosting, distribution, and analytics platform. This app lets users manage Simplecast podcast resources, episodes, catalog metadata, and analytics through the Simplecast API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simplecast/latest
- **Actions:** 62
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.simplecast.com
- **Vendor API docs:** https://apidocs.simplecast.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Podcasts](actions/list-podcasts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplecast/actions/list-podcasts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (62)

### Analytics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Summary](actions/get-analytics-summary.md) | read | Retrieves analytics summary data from Simplecast. |

### Application Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Application Analytics](actions/list-application-analytics.md) | read | Retrieves application analytics from Simplecast. |

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get Author](actions/get-author.md) | read | Retrieves an author from Simplecast by ID. |

### Browser Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Browser Analytics](actions/list-browser-analytics.md) | read | Retrieves browser analytics from Simplecast. |

### Campaign Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Analytics](actions/list-campaign-analytics.md) | read | Retrieves campaign analytics from Simplecast. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Simplecast. |

### Device Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Device Analytics](actions/list-device-analytics.md) | read | Retrieves device analytics from Simplecast. |

### Device Class Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Device Class Analytics](actions/list-device-class-analytics.md) | read | Retrieves device class analytics from Simplecast. |

### Distribution Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Distribution Channel](actions/get-distribution-channel.md) | read | Retrieves a distribution channel from Simplecast by ID. |
| [List Distribution Channels](actions/list-distribution-channels.md) | read | Retrieves distribution channels from Simplecast. |

### Download Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Download Analytics](actions/list-download-analytics.md) | read | Retrieves download analytics from Simplecast. |

### Embed Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Embed Analytics](actions/get-embed-analytics.md) | read | Retrieves embed analytics from Simplecast. |

### Embed Completion Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Embed Average Completion](actions/get-embed-average-completion.md) | read | Retrieves embed average completion analytics from Simplecast. |

### Embed Episode Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Embed Episode Analytics](actions/list-embed-episode-analytics.md) | read | Retrieves embed episode analytics from Simplecast. |

### Embed Heatmap Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Embed Heatmap Analytics](actions/get-embed-heatmap-analytics.md) | read | Retrieves embed heatmap analytics from Simplecast. |

### Embed Listen Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Embed Listen Analytics](actions/list-embed-listen-analytics.md) | read | Retrieves embed listen analytics from Simplecast. |

### Embed Location Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Embed Location Analytics](actions/list-embed-location-analytics.md) | read | Retrieves embed location analytics from Simplecast. |

### Embed Speed Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Embed Speed Analytics](actions/list-embed-speed-analytics.md) | read | Retrieves embed playback speed analytics from Simplecast. |

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode](actions/get-episode.md) | read | Retrieves an episode from Simplecast by ID. |
| [List Podcast Episodes](actions/list-podcast-episodes.md) | read | Retrieves episodes for a podcast from Simplecast. |

### Episode Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Analytics](actions/list-episode-analytics.md) | read | Retrieves episode analytics from Simplecast. |

### Episode Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Episode Audio](actions/upload-episode-audio.md) | create | Uploads episode audio to Simplecast. |

### Episode Author

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Authors](actions/list-episode-authors.md) | read | Retrieves authors for an episode from Simplecast. |

### Episode Average Download Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Average Episode Downloads](actions/get-average-episode-downloads.md) | read | Retrieves average episode downloads from Simplecast. |

### Episode Hours Listened Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode Hours Listened](actions/get-episode-hours-listened.md) | read | Retrieves episode hours listened from Simplecast. |

### Episode Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode Keyword](actions/get-episode-keyword.md) | read | Retrieves an episode keyword from Simplecast by ID. |
| [List Episode Keywords](actions/list-episode-keywords.md) | read | Retrieves keywords for an episode from Simplecast. |

### Episode Listener Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Listener Analytics](actions/list-episode-listener-analytics.md) | read | Retrieves episode listener analytics from Simplecast. |

### Episode Marker

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode Marker](actions/get-episode-marker.md) | read | Retrieves an episode marker from Simplecast by ID. |
| [List Episode Markers](actions/list-episode-markers.md) | read | Retrieves markers for an episode from Simplecast. |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword](actions/get-keyword.md) | read | Retrieves a keyword from Simplecast by ID. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link](actions/get-link.md) | read | Retrieves a link from Simplecast by ID. |

### Listener Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Listener Analytics](actions/list-listener-analytics.md) | read | Retrieves listener analytics from Simplecast. |

### Listening Method Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Listening Method Analytics](actions/list-listening-method-analytics.md) | read | Retrieves listening method analytics from Simplecast. |

### Location Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Location Analytics](actions/list-location-analytics.md) | read | Retrieves location analytics from Simplecast. |

### Network Type Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Network Type Analytics](actions/list-network-type-analytics.md) | read | Retrieves network type analytics from Simplecast. |

### Oembed

| Action | Operation | Description |
| --- | --- | --- |
| [Get OEmbed](actions/get-oembed.md) | read | Retrieves oEmbed data from Simplecast. |

### Operating System Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Operating System Analytics](actions/list-operating-system-analytics.md) | read | Retrieves operating system analytics from Simplecast. |

### Podcast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast](actions/get-podcast.md) | read | Retrieves a podcast from Simplecast by ID. |
| [List Podcasts](actions/list-podcasts.md) | read | Retrieves podcasts from Simplecast. |

### Podcast Author

| Action | Operation | Description |
| --- | --- | --- |
| [List Podcast Authors](actions/list-podcast-authors.md) | read | Retrieves authors for a podcast from Simplecast. |

### Podcast Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Category](actions/get-podcast-category.md) | read | Retrieves a podcast category from Simplecast by ID. |
| [List Podcast Categories](actions/list-podcast-categories.md) | read | Retrieves categories for a podcast from Simplecast. |

### Podcast Distribution Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Distribution Channel](actions/get-podcast-distribution-channel.md) | read | Retrieves a podcast distribution channel from Simplecast by ID. |
| [List Podcast Distribution Channels](actions/list-podcast-distribution-channels.md) | read | Retrieves distribution channels for a podcast from Simplecast. |

### Podcast Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Keyword](actions/get-podcast-keyword.md) | read | Retrieves a podcast keyword from Simplecast by ID. |
| [List Podcast Keywords](actions/list-podcast-keywords.md) | read | Retrieves keywords for a podcast from Simplecast. |

### Podcast Listener Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Podcast Listener Analytics](actions/list-podcast-listener-analytics.md) | read | Retrieves podcast listener analytics from Simplecast. |

### Podcast Rss Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast RSS](actions/get-podcast-rss.md) | read | Retrieves a podcast RSS feed from Simplecast. |

### Podcast Subcategory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Subcategory](actions/get-podcast-subcategory.md) | read | Retrieves a podcast subcategory from Simplecast by ID. |
| [List Podcast Subcategories](actions/list-podcast-subcategories.md) | read | Retrieves podcast subcategories from Simplecast. |

### Provider Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Provider Analytics](actions/list-provider-analytics.md) | read | Retrieves provider analytics from Simplecast. |

### Recent Listener Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Last 7 Days Listeners](actions/get-last-7-days-listeners.md) | read | Retrieves last 7 days listener analytics from Simplecast. |

### Season

| Action | Operation | Description |
| --- | --- | --- |
| [Get Season](actions/get-season.md) | read | Retrieves a season from Simplecast by ID. |
| [List Podcast Seasons](actions/list-podcast-seasons.md) | read | Retrieves seasons for a podcast from Simplecast. |

### Season Episode

| Action | Operation | Description |
| --- | --- | --- |
| [List Season Episodes](actions/list-season-episodes.md) | read | Retrieves episodes for a season from Simplecast. |

### Technology Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Technology Analytics](actions/get-technology-analytics.md) | read | Retrieves technology analytics from Simplecast. |

### Time Of Week Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Of Week Analytics](actions/get-time-of-week-analytics.md) | read | Retrieves time-of-week analytics from Simplecast. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [List Timezones](actions/list-timezones.md) | read | Retrieves timezones from Simplecast. |

### Top Episode Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Top Episodes](actions/list-top-episodes.md) | read | Retrieves top episodes from Simplecast analytics. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Simplecast. |

### Web Player Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [List Web Player Analytics](actions/list-web-player-analytics.md) | read | Retrieves web player analytics from Simplecast. |

