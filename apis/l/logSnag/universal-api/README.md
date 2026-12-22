# <img src="https://images.mindcloud.co/apps/icons/logsnag-icon_1776187386479.png" alt="LogSnag logo" width="28" height="28"> LogSnag: Universal API

LogSnag is an event monitoring API for publishing logs, identifying users, and tracking numeric insights in real time.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/logSnag/latest
- **Category:** IT Operations / Observability
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://logsnag.com
- **Vendor API docs:** https://docs.logsnag.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Group User](actions/group-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logSnag/actions/group-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string",
    "groupId": "string",
    "userId": "string"
  }
}'
```

## Actions (6)

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Group User](actions/group-user.md) | update |  |

### Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Mutate Insight](actions/mutate-insight.md) | update |  |
| [Publish Insight](actions/publish-insight.md) | create |  |

### Log Event

| Action | Operation | Description |
| --- | --- | --- |
| [Publish Log Event](actions/publish-log-event.md) | create |  |

### Page View

| Action | Operation | Description |
| --- | --- | --- |
| [Track Page View](actions/track-page-view.md) | create |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Identify User](actions/identify-user.md) | update |  |

