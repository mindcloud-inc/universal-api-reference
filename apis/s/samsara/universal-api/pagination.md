# Samsara Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Samsara expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samsara/actions/get-hos-clocks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Samsara actions that support pagination

- [Create Driver](actions/create-driver.md)
- [Get HOS Clocks](actions/get-hos-clocks.md)
- [Get Vehicle Locations](actions/get-vehicle-locations.md)
- [Get Vehicle Stats](actions/get-vehicle-stats.md)
- [List Addresses](actions/list-addresses.md)
- [List Drivers](actions/list-all-drivers.md)
- [List Tags](actions/list-all-tags1.md)
- [List Vehicles](actions/list-all-vehicles.md)
- [List Assets](actions/list-assets.md)
- [List Driver-Vehicle Assignments](actions/list-driver-vehicle-assignments.md)
- [List Equipment](actions/list-equipment.md)
- [List Routes](actions/list-routes.md)
- [List Trailers](actions/list-trailers.md)
- [List User Roles](actions/list-user-roles.md)
- [List Users](actions/list-users.md)
- [Stream DVIR Defects](actions/stream-dvir-defects.md)
- [Stream DVIRs](actions/stream-dvirs.md)
- [Update Driver](actions/update-driver.md)
