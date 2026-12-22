# <img src="https://images.mindcloud.co/apps/icons/postpone_1774019218902.png" alt="Postpone logo" width="28" height="28"> Postpone: Universal API

Schedule posts, manage tags, and track social media analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postpone/latest
- **Category:** Marketing / Social Media
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.postpone.app
- **Vendor API docs:** https://developers.postpone.app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Aggregate Post Metrics](actions/get-aggregate-post-metrics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postpone/actions/get-aggregate-post-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.startDate": "string",
    "variables.endDate": "string"
  }
}'
```

## Actions (24)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregate Post Metrics](actions/get-aggregate-post-metrics.md) | read | Retrieves aggregate post metrics from Postpone. |
| [Get Aggregate Social Account Post Metrics](actions/get-aggregate-social-account-post-metrics.md) | read | Retrieves aggregate social account post metrics from Postpone. |
| [Get Post Time Series Metrics](actions/get-post-time-series-metrics.md) | read | Retrieves post time series metrics from Postpone. |
| [List Bluesky Submissions](actions/list-bluesky-submissions.md) | read | Retrieves Bluesky submissions from Postpone. |
| [List Facebook Submissions](actions/list-facebook-submissions.md) | read | Retrieves Facebook submissions from Postpone. |
| [List Instagram Submissions](actions/list-instagram-submissions.md) | read | Retrieves Instagram submissions from Postpone. |
| [List LinkedIn Submissions](actions/list-linkedin-submissions.md) | read | Retrieves LinkedIn submissions from Postpone. |
| [List Pinterest Submissions](actions/list-pinterest-submissions.md) | read | Retrieves Pinterest submissions from Postpone. |
| [List Reddit Submissions](actions/list-reddit-submissions.md) | read | Retrieves Reddit submissions from Postpone. |
| [List Threads Submissions](actions/list-threads-submissions.md) | read | Retrieves Threads submissions from Postpone. |
| [List Twitter Submissions](actions/list-twitter-submissions.md) | read | Retrieves X/Twitter submissions from Postpone. |
| [Schedule Bluesky Post](actions/schedule-bluesky-post.md) | create | Schedules a Bluesky post in Postpone. |
| [Schedule Facebook Post](actions/schedule-facebook-post.md) | create | Schedules a Facebook post in Postpone. |
| [Schedule Instagram Post](actions/schedule-instagram-post.md) | create | Schedules an Instagram post in Postpone. |
| [Schedule LinkedIn Post](actions/schedule-linkedin-post.md) | create | Schedules a LinkedIn post in Postpone. |
| [Schedule Pinterest Post](actions/schedule-pinterest-post.md) | create | Schedules a Pinterest post in Postpone. |
| [Schedule Reddit Post](actions/schedule-reddit-post.md) | create | Schedules a Reddit post in Postpone. |
| [Schedule Threads Post](actions/schedule-threads-post.md) | create | Schedules a Threads post in Postpone. |
| [Schedule Tweet](actions/schedule-tweet.md) | create | Schedules a tweet in Postpone. |

### Media File

| Action | Operation | Description |
| --- | --- | --- |
| [List Media](actions/list-media.md) | read | Retrieves media from Postpone. |

### Post Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Tags](actions/list-post-tags.md) | read | Retrieves post tags from Postpone. |

### Scheduled Slot

| Action | Operation | Description |
| --- | --- | --- |
| [List Next Schedule Dates](actions/list-next-schedule-dates.md) | read | Retrieves next scheduled post dates from Postpone. |

### Social Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Social Accounts](actions/list-social-accounts.md) | read | Retrieves social accounts from Postpone. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves your profile from Postpone. |

