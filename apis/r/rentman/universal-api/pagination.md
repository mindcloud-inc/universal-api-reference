# Rentman Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Rentman expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Rentman actions that support pagination

- [List Appointments](actions/list-appointments.md)
- [List Contact Persons](actions/list-contact-persons.md)
- [List Contacts](actions/list-contacts.md)
- [List Crew](actions/list-crew.md)
- [List Crew Rates](actions/list-crew-rates.md)
- [List Equipment](actions/list-equipment.md)
- [List Equipment Serial Numbers](actions/list-equipment-serial-numbers.md)
- [List Invoices](actions/list-invoices.md)
- [List Project Crew](actions/list-project-crew.md)
- [List Project Equipment](actions/list-project-equipment.md)
- [List Project Functions](actions/list-project-functions.md)
- [List Project Subprojects](actions/list-project-subprojects.md)
- [List Projects](actions/list-projects.md)
- [List Vehicles](actions/list-vehicles.md)
