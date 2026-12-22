# <img src="https://images.mindcloud.co/apps/icons/the-odds-api-icon-square_1776180805773.png" alt="The Odds logo" width="28" height="28"> The Odds: Universal API

Official sports odds, scores, events, participants, and historical odds data from The Odds API v4.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/theOddsAPI/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://the-odds-api.com
- **Vendor API docs:** https://the-odds-api.com/liveapi/guides/v4/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sports](actions/list-sports.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-sports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves sports events from The Odds API. |

### Event Market

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Markets](actions/get-event-markets.md) | read | Retrieves markets for a specific event from The Odds API. |

### Event Odds

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Odds](actions/get-event-odds.md) | read | Retrieves odds for a specific event from The Odds API. |

### Historical Event Odds Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Event Odds](actions/get-historical-event-odds.md) | read | Retrieves historical odds for a specific event from The Odds API. |

### Historical Event Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [List Historical Events](actions/list-historical-events.md) | read | Retrieves historical events from The Odds API. |

### Historical Odds Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [List Historical Odds](actions/list-historical-odds.md) | read | Retrieves historical odds from The Odds API. |

### Odds Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Odds](actions/list-odds.md) | read | Retrieves odds for sports events from The Odds API. |

### Participant

| Action | Operation | Description |
| --- | --- | --- |
| [List Participants](actions/list-participants.md) | read | Retrieves participants for a sport from The Odds API. |

### Score Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Scores](actions/list-scores.md) | read | Retrieves scores for sports events from The Odds API. |

### Sport

| Action | Operation | Description |
| --- | --- | --- |
| [List Sports](actions/list-sports.md) | read | Retrieves supported sports from The Odds API. |

