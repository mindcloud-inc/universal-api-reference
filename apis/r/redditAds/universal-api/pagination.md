# Reddit Ads Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Reddit Ads expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redditAds/actions/get-a-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adAccountId": "string",
    "data": {}
  },
  "limit": 25,
  "offset": 0
}'
```

## Reddit Ads actions that support pagination

- [Get A Report](actions/get-a-report.md)
- [Get Ad Account History](actions/get-ad-account-history.md)
- [List Ad Accounts By Business](actions/list-ad-accounts-by-business.md)
- [List Ad Groups](actions/list-ad-groups.md)
- [List Ads](actions/list-ads.md)
- [List Campaigns](actions/list-campaigns.md)
- [List Devices](actions/list-devices.md)
- [List Lead Gen Forms](actions/list-lead-gen-forms.md)
- [List My Businesses](actions/list-my-businesses.md)
- [List Pixels By Ad Account](actions/list-pixels-by-ad-account.md)
- [List Pixels By Business](actions/list-pixels-by-business.md)
- [List Saved Audiences](actions/list-saved-audiences.md)
- [List User Custom Audiences](actions/list-user-custom-audiences.md)
- [Query Ad Accounts](actions/query-ad-accounts.md)
- [Search Communities](actions/search-communities.md)
