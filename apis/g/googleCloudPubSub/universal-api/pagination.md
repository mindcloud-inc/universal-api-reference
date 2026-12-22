# Google Cloud Pub/Sub Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Google Cloud Pub/Sub expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/list-schema-revisions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  },
  "limit": 25,
  "offset": 0
}'
```

## Google Cloud Pub/Sub actions that support pagination

- [List Schema Revisions](actions/list-schema-revisions.md)
- [List Schemas](actions/list-schemas.md)
- [List Snapshots](actions/list-snapshots.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Topic Snapshots](actions/list-topic-snapshots.md)
- [List Topic Subscriptions](actions/list-topic-subscriptions.md)
- [List Topics](actions/list-topics.md)
