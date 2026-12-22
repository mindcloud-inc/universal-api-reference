# World Health Organization Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model World Health Organization expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-age-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## World Health Organization actions that support pagination

- [List Age Groups](actions/list-age-groups.md)
- [List Countries](actions/list-countries.md)
- [List Dimension Values](actions/list-dimension-values.md)
- [List Dimensions](actions/list-dimensions.md)
- [List Income Groups](actions/list-income-groups.md)
- [List Indicator Data](actions/list-indicator-data.md)
- [List Indicator Dimensions](actions/list-indicator-dimensions.md)
- [List Indicators](actions/list-indicators.md)
- [List Publish States](actions/list-publish-states.md)
- [List Region Countries](actions/list-region-countries.md)
- [List Sex Values](actions/list-sex-values.md)
- [List WHO Regions](actions/list-who-regions.md)
- [List Year Values](actions/list-year-values.md)
