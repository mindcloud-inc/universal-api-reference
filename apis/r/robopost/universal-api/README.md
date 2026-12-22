# <img src="https://images.mindcloud.co/apps/icons/robopost_1775084072773.png" alt="Robopost logo" width="28" height="28"> Robopost: Universal API

Robopost helps teams create, schedule, publish, and automate social media content across channels.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/robopost/latest
- **Category:** Marketing / Social Media
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://robopost.app/
- **Vendor API docs:** https://robopost.app/docs/robopost-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key](actions/validate-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/robopost/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Aggregated Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregated Analytics by ID](actions/get-aggregated-analytics-by-id.md) | read | Retrieves aggregated analytics from Robopost by ID. |
| [List Aggregated Analytics](actions/list-aggregated-analytics.md) | read | Retrieves aggregated analytics from Robopost. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from Robopost. |

### Health Check

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Retrieves health check status from Robopost. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Media](actions/upload-media.md) | create | Uploads media to Robopost. |

### Post Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Collections](actions/list-post-collections.md) | read | Retrieves post collections from Robopost. |

### Scheduled Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scheduled Posts](actions/create-scheduled-posts.md) | create | Creates scheduled posts in Robopost. |

### Social Inbox Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Social Inbox Item](actions/get-social-inbox-item.md) | read | Retrieves a social inbox item from Robopost. |
| [List Social Inbox Items](actions/list-social-inbox-items.md) | read | Retrieves social inbox items from Robopost. |

### Social Inbox Thread

| Action | Operation | Description |
| --- | --- | --- |
| [List GMB Threads for One Channel](actions/list-gmb-threads-for-one-channel.md) | read | Retrieves Google Business threads for one Robopost channel. |
| [List Social Inbox Threads Grouped by Post](actions/list-social-inbox-threads-grouped-by-post.md) | read | Retrieves social inbox threads grouped by post from Robopost. |

### Social Inbox Unread Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unread Count](actions/get-unread-count.md) | read | Retrieves the unread inbox count from Robopost. |

### Social Inbox Unread Counts By Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unread Count by Channel](actions/get-unread-count-by-channel.md) | read | Retrieves unread inbox counts by channel from Robopost. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read | Retrieves API key validation details from Robopost. |

### Video Series

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video Series](actions/create-video-series.md) | create | Creates a video series in Robopost. |
| [Delete Video Series](actions/delete-video-series.md) | delete | Deletes an existing video series from Robopost. |
| [Get Video Series](actions/get-video-series.md) | read | Retrieves a video series from Robopost. |
| [List Video Series](actions/list-video-series.md) | read | Retrieves video series from Robopost. |
| [Update Video Series](actions/update-video-series.md) | update | Updates an existing video series in Robopost. |

### Video Task

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Video Task](actions/cancel-video-task.md) | delete | Deletes an existing video task from Robopost. |
| [Create Video Generation Task](actions/create-video-generation-task.md) | create | Creates a video generation task in Robopost. |
| [Get Video Task](actions/get-video-task.md) | read | Retrieves a video task from Robopost. |
| [Get Video Task Details](actions/get-video-task-details.md) | read | Retrieves video task details from Robopost. |
| [List Video Tasks](actions/list-video-tasks.md) | read | Retrieves video tasks from Robopost. |

