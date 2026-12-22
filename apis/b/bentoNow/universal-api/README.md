# <img src="https://images.mindcloud.co/apps/icons/bento-logo_1774294001705.png" alt="Bento Now logo" width="28" height="28"> Bento Now: Universal API

Manage Bento subscribers, broadcasts, emails, and engagement events

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bentoNow/latest
- **Category:** Marketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bentonow.com
- **Vendor API docs:** https://bentonow.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Tags](actions/get-tags.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bentoNow/actions/get-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a custom profile field in Bento Now. |
| [Get Fields](actions/get-fields.md) | read | Retrieves custom fields from Bento Now. |

### Email Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Broadcasts](actions/create-broadcasts.md) | create | Creates a broadcast campaign in Bento Now. |
| [Get Broadcasts](actions/get-broadcasts.md) | read | Retrieves broadcast history and metadata from Bento Now. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sequence Email](actions/create-sequence-email.md) | create | Creates an email template in a Bento Now sequence. |
| [Get Email Template](actions/get-email-template.md) | read | Retrieves an email template with stats from Bento Now. |
| [Update Email Template](actions/update-email-template.md) | update | Updates an email template subject or HTML in Bento Now. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Create Emails](actions/create-emails.md) | create | Queues transactional emails in Bento Now. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Events](actions/create-events.md) | create | Tracks user activity in Bento Now. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment Stats](actions/get-segment-stats.md) | read | Retrieves subscriber statistics for a Bento Now segment. |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequences](actions/get-sequences.md) | read | Retrieves sequences and email templates from Bento Now. |

### Site Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Stats](actions/get-site-stats.md) | read | Retrieves site subscriber statistics from Bento Now. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Bento Now. |
| [Find Subscriber](actions/find-subscriber.md) | read | Finds a subscriber in Bento Now by email or UUID. |
| [Import Subscribers](actions/import-subscribers.md) | update | Imports subscribers into Bento Now without triggering automations. |
| [Run Subscriber Command](actions/run-subscriber-command.md) | update | Runs a targeted subscriber command in Bento Now. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a custom tag in Bento Now. |
| [Get Tags](actions/get-tags.md) | read | Retrieves account tags from Bento Now. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflows](actions/get-workflows.md) | read | Retrieves workflows and email templates from Bento Now. |

