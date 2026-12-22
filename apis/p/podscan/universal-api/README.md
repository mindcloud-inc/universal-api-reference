# <img src="https://images.mindcloud.co/apps/icons/podscan_1775847574219.png" alt="Podscan logo" width="28" height="28"> Podscan: Universal API

Search Podscan podcasts, episodes, mentions, entities, and team-managed alerts from the Podscan REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/podscan/latest
- **Actions:** 48
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://podscan.fm
- **Vendor API docs:** https://podscan.fm/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podscan/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (48)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Alert](actions/get-team-alert.md) | read | Retrieves a team alert from Podscan. |
| [List Team Alerts](actions/list-team-alerts.md) | read | Retrieves alerts for a team from Podscan. |

### Alert Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Alert Group](actions/get-team-alert-group.md) | read | Retrieves a team alert group from Podscan. |
| [List Team Alert Groups](actions/list-team-alert-groups.md) | read | Retrieves alert groups for a team from Podscan. |

### Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Analysis](actions/get-podcast-analysis.md) | read | Retrieves podcast analysis data from Podscan. |

### Appearance

| Action | Operation | Description |
| --- | --- | --- |
| [List Entity Appearances](actions/list-entity-appearances.md) | read | Retrieves entity appearance records from Podscan. |

### Brand Safety

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode Brand Safety](actions/get-episode-brand-safety.md) | read | Retrieves episode brand safety details from Podscan. |
| [Get Podcast Brand Safety](actions/get-podcast-brand-safety.md) | read | Retrieves podcast brand safety details from Podscan. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves category records from your Podscan account. |

### Chart History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Chart History](actions/get-podcast-chart-history.md) | read | Retrieves podcast chart history from Podscan. |

### Engagement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode Engagement](actions/get-episode-engagement.md) | read | Retrieves episode engagement details from Podscan. |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity](actions/get-entity.md) | read | Retrieves an entity record from Podscan. |
| [List Episode Entities](actions/list-episode-entities.md) | read | Retrieves entities mentioned in an episode from Podscan. |
| [List Similar Entities](actions/list-similar-entities.md) | read | Retrieves similar entity matches from Podscan. |
| [Search Entities](actions/search-entities.md) | read | Finds entities in Podscan by search text. |

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode](actions/get-episode.md) | read | Retrieves an episode record from Podscan. |
| [Get Latest Podcast Episode](actions/get-latest-podcast-episode.md) | read | Retrieves the latest podcast episode from Podscan. |
| [List Podcast Episodes](actions/list-podcast-episodes.md) | read | Retrieves episodes for a podcast from Podscan. |
| [List Recent Episodes](actions/list-recent-episodes.md) | read | Retrieves recent episode listings from Podscan. |
| [List Topic Episodes](actions/list-topic-episodes.md) | read | Retrieves episodes for a topic from Podscan. |
| [Search Episodes](actions/search-episodes.md) | read | Finds episodes in Podscan by search text. |

### Episode Demographics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode Demographics](actions/get-episode-demographics.md) | read | Retrieves episode demographics data from Podscan. |

### Guest

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Podcast Guest](actions/get-latest-podcast-guest.md) | read | Retrieves the latest podcast guest from Podscan. |

### Iab Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get IAB Category](actions/get-iab-category.md) | read | Retrieves an IAB category from Podscan. |
| [List IAB Categories](actions/list-iab-categories.md) | read | Retrieves IAB category records from Podscan. |

### Podcast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast](actions/get-podcast.md) | read | Retrieves a podcast record from Podscan. |
| [List Publisher Podcasts](actions/list-publisher-podcasts.md) | read | Retrieves podcasts for a publisher from Podscan. |
| [List Related Podcasts](actions/list-related-podcasts.md) | read | Retrieves related podcast recommendations from Podscan. |
| [List Sponsor Podcasts](actions/list-sponsor-podcasts.md) | read | Retrieves podcasts for a sponsor from Podscan. |
| [Search Podcasts](actions/search-podcasts.md) | read | Finds podcasts in Podscan by search text. |

### Podcast Demographics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Demographics](actions/get-podcast-demographics.md) | read | Retrieves podcast demographics data from Podscan. |

### Podcast Discovery

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Similar Podcasts](actions/discover-similar-podcasts.md) | read | Retrieves similar podcast recommendations from Podscan. |

### Podcast Ranking

| Action | Operation | Description |
| --- | --- | --- |
| [List Podcast Rankings](actions/list-podcast-rankings.md) | read | Retrieves podcast ranking data from Podscan. |

### Publisher

| Action | Operation | Description |
| --- | --- | --- |
| [Get Publisher](actions/get-publisher.md) | read | Retrieves a publisher record from Podscan. |
| [Search Publishers](actions/search-publishers.md) | read | Finds publishers in Podscan by search text. |

### Sponsor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Podcast Sponsor](actions/get-latest-podcast-sponsor.md) | read | Retrieves the latest podcast sponsor from Podscan. |
| [Get Sponsor](actions/get-sponsor.md) | read | Retrieves a sponsor record from Podscan. |
| [List Sponsors](actions/list-sponsors.md) | read | Retrieves sponsor records from your Podscan account. |
| [Search Sponsors](actions/search-sponsors.md) | read | Finds sponsors in Podscan by search text. |

### Sponsor Trend

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sponsor Trend](actions/get-sponsor-trend.md) | read | Retrieves sponsor trend data from Podscan. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves team records from your Podscan account. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Topic](actions/get-topic.md) | read | Retrieves a topic record from Podscan. |
| [Get Trending Topics](actions/get-trending-topics.md) | read | Retrieves trending topic results from Podscan. |
| [List Related Topics](actions/list-related-topics.md) | read | Retrieves related topic matches from Podscan. |
| [Search Topics](actions/search-topics.md) | read | Finds topics in Podscan by search text. |

### Topic Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Topic Collection](actions/get-topic-collection.md) | read | Retrieves a topic collection from Podscan. |
| [List Topic Collections](actions/list-topic-collections.md) | read | Retrieves topic collection records from Podscan. |

### Topic Demographics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Topic Demographics](actions/get-topic-demographics.md) | read | Retrieves topic demographics data from Podscan. |

