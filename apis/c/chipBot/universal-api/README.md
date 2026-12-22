# <img src="https://images.mindcloud.co/apps/icons/chip-bot_1774893832584.png" alt="ChipBot logo" width="28" height="28"> ChipBot: Universal API

ChipBot combines video experiences, live chat, help-desk content, and reporting for customer-facing websites. This connector focuses on the currently documented HTTP API surface for domain-level video, messaging, help-desk, and reporting workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chipBot/latest
- **Category:** Support / Customer Success
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getchipbot.com/
- **Vendor API docs:** https://getchipbot.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Connect Domain](actions/connect-domain.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chipBot/actions/connect-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Articles](actions/list-articles.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Domain](actions/connect-domain.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Reply to Message](actions/reply-to-message.md) | create |  |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Get Thread](actions/get-thread.md) | read |  |

### Unique Hits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Detailed Unique Hits Report](actions/get-detailed-unique-hits-report.md) | read |  |
| [Get Unique Hits Report](actions/get-unique-hits-report.md) | read |  |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Video](actions/delete-video.md) | delete |  |
| [Get Video](actions/get-video.md) | read |  |
| [List Videos](actions/list-videos.md) | read |  |

### Video Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Detailed Video Analytics](actions/get-detailed-video-analytics.md) | read |  |
| [Get Video Analytics Summary](actions/get-video-analytics-summary.md) | read |  |
| [Get Video Analytics Views by URL](actions/get-video-analytics-views-by-url.md) | read |  |

### Video Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Request Video Service Token](actions/request-video-service-token.md) | read |  |
| [Request Video Upload Token](actions/request-video-upload-token.md) | create |  |

