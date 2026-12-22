# <img src="https://images.mindcloud.co/apps/icons/favicon-27_1777311129194.png" alt="Saleshandy logo" width="28" height="28"> Saleshandy: Universal API

Manage prospects, sequences, email outreach, and campaign analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/saleshandy/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.saleshandy.com/
- **Vendor API docs:** https://developer.saleshandy.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sequences](actions/list-sequences.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/saleshandy/actions/list-sequences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read |  |

### Dnc Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get DNC List Items](actions/get-dnc-list-items.md) | read |  |
| [Search DNC Items](actions/search-dnc-items.md) | read |  |

### Dnc List

| Action | Operation | Description |
| --- | --- | --- |
| [List DNC Lists](actions/list-dnc-lists.md) | read |  |

### Enrich Rate Limits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enrich Rate Limits](actions/get-enrich-rate-limits.md) | read |  |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read |  |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [List Prospects](actions/list-prospects.md) | read |  |

### Prospect Sequence History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prospect Minimal Sequences](actions/get-prospect-minimal-sequences.md) | read |  |

### Prospect Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Prospect Tags](actions/list-prospect-tags.md) | read |  |

### Prospect Verification Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prospect Verification Status](actions/get-prospect-verification-status.md) | read |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedules](actions/list-schedules.md) | read |  |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sequence](actions/create-sequence.md) | create |  |
| [List Sequences](actions/list-sequences.md) | read |  |

### Sequence Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sequence Schedule](actions/update-sequence-schedule.md) | update |  |

### Sequence Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequence Settings](actions/get-sequence-settings.md) | read |  |

### Sequence Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequence Stats](actions/get-sequence-stats.md) | read |  |

### Sequence Step

| Action | Operation | Description |
| --- | --- | --- |
| [List Sequence Steps](actions/list-sequence-steps.md) | read |  |

### Sequence Step Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequence Step Variants](actions/get-sequence-step-variants.md) | read |  |

### Task Counts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Counts](actions/get-task-counts.md) | read |  |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read |  |

