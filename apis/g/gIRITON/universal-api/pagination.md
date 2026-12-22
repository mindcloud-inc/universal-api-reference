# GIRITON Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model GIRITON expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/list-agenda-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agendaId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## GIRITON actions that support pagination

- [List Agenda Records](actions/list-agenda-records.md)
- [List Agendas](actions/list-agendas.md)
- [List Attendance Data](actions/list-attendance-data.md)
- [List Closed Attendance](actions/list-closed-attendance.md)
- [List Documents](actions/list-documents.md)
- [List Projects](actions/list-projects.md)
- [List Users Activity](actions/list-users-activity.md)
- [List Users Employed Between Dates](actions/list-users-employed-between-dates.md)
- [List Users Employed On Date](actions/list-users-employed-on-date.md)
