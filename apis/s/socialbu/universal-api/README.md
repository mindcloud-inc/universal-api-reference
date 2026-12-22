# <img src="https://images.mindcloud.co/apps/icons/socialbu_1776779364223.png" alt="Socialbu logo" width="28" height="28"> Socialbu: Universal API

SocialBu helps teams create, schedule, publish, and manage social media content across connected accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/socialbu/latest
- **Actions:** 49
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://socialbu.com/
- **Vendor API docs:** https://socialbu.com/developers/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (49)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | create | Creates an access token for SocialBu API requests. |

### Account Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounts Metrics](actions/get-accounts-metrics.md) | read | Retrieves account metrics from SocialBu insights. |

### Ai Tool

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Tools](actions/list-ai-tools.md) | read | Retrieves available AI tools from SocialBu. |

### Ai Tool Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run AI Tool](actions/run-ai-tool.md) | create | Runs an AI tool in SocialBu. |

### Automation Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation Logs](actions/get-automation-logs.md) | read | Retrieves automation logs from SocialBu insights. |

### Conversation Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Open Conversations Count](actions/get-open-conversations-count.md) | read | Retrieves open conversation counts from SocialBu. |

### Curation Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Curation Item](actions/get-curation-item.md) | read | Retrieves a curated content item by ID from SocialBu. |
| [List Curation Items](actions/list-curation-items.md) | read | Retrieves curated content items from SocialBu. |

### Curation Topic

| Action | Operation | Description |
| --- | --- | --- |
| [List Curation Topics](actions/list-curation-topics.md) | read | Retrieves curation search suggestions from SocialBu. |

### Engagement Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Engagement Rate](actions/get-engagement-rate.md) | read | Retrieves engagement rate from SocialBu insights. |

### Engagement Trend

| Action | Operation | Description |
| --- | --- | --- |
| [Get Engagement Trend](actions/get-engagement-trend.md) | read | Retrieves engagement trends from SocialBu insights. |

### Follower Growth

| Action | Operation | Description |
| --- | --- | --- |
| [Get Followers Growth](actions/get-followers-growth.md) | read | Retrieves follower growth from SocialBu insights. |

### Followers Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Followers](actions/get-all-followers.md) | read | Retrieves follower counts for SocialBu accounts. |

### Media Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Check Media Upload Status](actions/check-media-upload-status.md) | read | Retrieves the status of a SocialBu media upload. |
| [Initiate Media Upload](actions/initiate-media-upload.md) | create | Initiates a media upload to SocialBu. |
| [Upload Media by URL](actions/upload-media-by-url.md) | create | Uploads media to SocialBu from a public URL. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification](actions/get-notification.md) | read | Retrieves a notification by ID from SocialBu. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from SocialBu. |
| [List Unread Notifications](actions/list-unread-notifications.md) | read | Retrieves unread notifications from SocialBu. |
| [Mark All Notifications as Read](actions/mark-all-notifications-as-read.md) | update | Marks all notifications as read in SocialBu. |
| [Mark Notification as Read](actions/mark-notification-as-read.md) | update | Marks a notification as read in SocialBu. |
| [Mark Notification as Unread](actions/mark-notification-as-unread.md) | update | Marks a notification as unread in SocialBu. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in SocialBu. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from SocialBu. |
| [Get Post](actions/get-post.md) | read | Retrieves a post by ID from SocialBu. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from SocialBu. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in SocialBu. |

### Post Insights

| Action | Operation | Description |
| --- | --- | --- |
| [Get Posts Counts](actions/get-posts-counts.md) | read | Retrieves post counts from SocialBu insights. |

### Post Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Posts Metrics](actions/get-posts-metrics.md) | read | Retrieves post metrics from SocialBu insights. |

### Post Supported Options

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supported Post Options](actions/get-supported-post-options.md) | read | Retrieves supported posting options for SocialBu accounts. |

### Queue

| Action | Operation | Description |
| --- | --- | --- |
| [List Queues](actions/list-queues.md) | read | Retrieves publishing queues from SocialBu. |
| [Shuffle Queue](actions/shuffle-queue.md) | update | Shuffles posts in a SocialBu queue. |

### Queue Post

| Action | Operation | Description |
| --- | --- | --- |
| [Add Post to Queue](actions/add-post-to-queue.md) | create | Adds a post to a specific SocialBu queue. |
| [List Queue Posts](actions/list-queue-posts.md) | read | Retrieves posts in a specific SocialBu queue. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Logout](actions/logout.md) | delete | Deletes the current SocialBu access token. |

### Social Account

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Account](actions/connect-account.md) | create | Connects a new social account to SocialBu. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an existing social account from SocialBu. |
| [Get Account](actions/get-account.md) | read | Retrieves a social account by ID from SocialBu. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves social accounts from SocialBu. |
| [Update Account](actions/update-account.md) | update | Updates an existing social account in SocialBu. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in SocialBu. |
| [Delete Team](actions/delete-team.md) | delete | Deletes an existing team from SocialBu. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from SocialBu. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in SocialBu. |

### Team Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Activity](actions/get-team-activity.md) | read | Retrieves team activity logs from SocialBu insights. |

### Team Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Metrics](actions/get-team-metrics.md) | read | Retrieves team metrics from SocialBu insights. |

### Top Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Posts](actions/get-top-posts.md) | read | Retrieves top-performing posts from SocialBu insights. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### User Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Stats](actions/get-user-stats.md) | read | Retrieves user stats from SocialBu insights. |

