# Golemio API Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Golemio API expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-air-quality-station-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Golemio API actions that support pagination

- [List Air Quality Station History](actions/list-air-quality-station-history.md)
- [List Air Quality Stations](actions/list-air-quality-stations.md)
- [List Bicycle Counters](actions/list-bicycle-counters.md)
- [List City Districts](actions/list-city-districts.md)
- [List Gardens](actions/list-gardens.md)
- [List Medical Institutions](actions/list-medical-institutions.md)
- [List Municipal Authorities](actions/list-municipal-authorities.md)
- [List Municipal Libraries](actions/list-municipal-libraries.md)
- [List Municipal Police Stations](actions/list-municipal-police-stations.md)
- [List Parking Locations](actions/list-parking-locations.md)
- [List Parking Machines](actions/list-parking-machines.md)
- [List Parking Measurements](actions/list-parking-measurements.md)
- [List Parking Tariffs](actions/list-parking-tariffs.md)
- [List Waste Collection Stations](actions/list-waste-collection-stations.md)
