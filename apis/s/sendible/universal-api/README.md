# <img src="https://images.mindcloud.co/apps/icons/sendible-logo_1774377068418.jpeg" alt="Sendible logo" width="28" height="28"> Sendible: Universal API

Manage social publishing, media, campaigns, and reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendible/latest
- **Category:** Marketing / Social Media
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sendible.com
- **Vendor API docs:** https://support.sendible.com/hc/en-us

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendible/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Abort Upload](actions/abort-upload.md) | delete |  |
| [Complete Upload](actions/complete-upload.md) | update |  |
| [Create Media](actions/create-media.md) | create |  |
| [Create Upload Intent](actions/create-upload-intent.md) | create |  |
| [Delete Media](actions/delete-media.md) | delete |  |
| [Get Media](actions/get-media.md) | read |  |
| [List Media](actions/list-media.md) | read |  |
| [List Recent Media](actions/list-recent-media.md) | read |  |
| [Rename Media](actions/rename-media.md) | update |  |
| [Search Images](actions/search-images.md) | read |  |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Holidays](actions/list-holidays.md) | read |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [Get Campaign Overview](actions/get-campaign-overview.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Media Library](actions/create-media-library.md) | create |  |
| [Delete Media Library](actions/delete-media-library.md) | delete |  |
| [List Media Libraries](actions/list-media-libraries.md) | read |  |
| [Rename Media Library](actions/rename-media-library.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Generate AI Content Variation](actions/generate-ai-content-variation.md) | read |  |
| [Generate AI Text](actions/generate-ai-text.md) | read |  |
| [Get Calendar Message](actions/get-calendar-message.md) | read |  |
| [List Calendar Messages](actions/list-calendar-messages.md) | read |  |
| [List Calendar Summary](actions/list-calendar-summary.md) | read |  |
| [Reschedule Message](actions/reschedule-message.md) | update |  |
| [Resolve Message Recipients](actions/resolve-message-recipients.md) | update |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Reminders](actions/list-reminders.md) | read |  |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Preview](actions/get-link-preview.md) | read |  |

### Queues

| Action | Operation | Description |
| --- | --- | --- |
| [List Queues](actions/list-queues.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Audience Report](actions/get-campaign-audience-report.md) | read |  |
| [Get Campaign Overview Report](actions/get-campaign-overview-report.md) | read |  |
| [Get Campaign Posts Report](actions/get-campaign-posts-report.md) | read |  |
| [Get TikTok Report](actions/get-tik-tok-report.md) | read |  |
| [List Quick Reports](actions/list-quick-reports.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Feature Tag](actions/disable-feature-tag.md) | delete |  |
| [Enable Feature Tag](actions/enable-feature-tag.md) | create |  |
| [List Togglable Features](actions/list-togglable-features.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [List Filters](actions/list-filters.md) | read |  |

