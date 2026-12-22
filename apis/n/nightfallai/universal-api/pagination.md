# Nightfall.ai Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Nightfall.ai expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/get-exfiltration-event-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Nightfall.ai actions that support pagination

- [Get Exfiltration Event Activity](actions/get-exfiltration-event-activity.md)
- [Get Posture Event Activity](actions/get-posture-event-activity.md)
- [Get Violation Activity](actions/get-violation-activity.md)
- [Get Violation Findings](actions/get-violation-findings.md)
- [List Endpoint Devices](actions/list-endpoint-devices.md)
- [List Exfiltration Events](actions/list-exfiltration-events.md)
- [List GitHub Repositories](actions/list-git-hub-repositories.md)
- [List Posture Events](actions/list-posture-events.md)
- [List Violations](actions/list-violations.md)
- [Search Exfiltration Events](actions/search-exfiltration-events.md)
- [Search Posture Events](actions/search-posture-events.md)
- [Search Violations](actions/search-violations.md)
