# Raisely Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Raisely expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-campaign-donations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Raisely actions that support pagination

- [List Campaign Donations](actions/list-campaign-donations.md)
- [List Campaign Profiles](actions/list-campaign-profiles.md)
- [List Campaign Subscriptions](actions/list-campaign-subscriptions.md)
- [List Campaigns](actions/list-campaigns.md)
- [List Donations](actions/list-donations.md)
- [List Profile Members](actions/list-profile-members.md)
- [List Profiles](actions/list-profiles.md)
- [List Subscription Donations](actions/list-subscription-donations.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Users](actions/list-users.md)
