# DailyMed Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model DailyMed expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-application-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## DailyMed actions that support pagination

- [List Application Numbers](actions/list-application-numbers.md)
- [List Drug Classes](actions/list-drug-classes.md)
- [List Drug Names](actions/list-drug-names.md)
- [List NDCs](actions/list-ndcs.md)
- [List RxCUIs](actions/list-rxcuis.md)
- [List SPLs](actions/list-spls.md)
- [List UNIIs](actions/list-uniis.md)
