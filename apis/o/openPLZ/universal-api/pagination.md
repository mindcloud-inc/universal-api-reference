# OpenPLZ Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model OpenPLZ expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/full-text-search-austria/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchTerm": "Wien Stephansplatz"
  },
  "limit": 25,
  "offset": 0
}'
```

## OpenPLZ actions that support pagination

- [Full Text Search Austria](actions/full-text-search-austria.md)
- [Full Text Search Germany](actions/full-text-search-germany.md)
- [Full Text Search Liechtenstein](actions/full-text-search-liechtenstein.md)
- [Full Text Search Switzerland](actions/full-text-search-switzerland.md)
- [List Austrian Districts by Federal Province](actions/list-austrian-districts-by-federal-province.md)
- [List Austrian Municipalities by Federal Province](actions/list-austrian-municipalities-by-federal-province.md)
- [List German Districts by Federal State](actions/list-german-districts-by-federal-state.md)
- [List German Government Regions by Federal State](actions/list-german-government-regions-by-federal-state.md)
- [List German Municipalities by Federal State](actions/list-german-municipalities-by-federal-state.md)
- [List Swiss Communes by Canton](actions/list-swiss-communes-by-canton.md)
- [List Swiss Districts by Canton](actions/list-swiss-districts-by-canton.md)
- [List Swiss Localities by Canton](actions/list-swiss-localities-by-canton.md)
- [Search Austrian Localities](actions/search-austrian-localities.md)
- [Search Austrian Streets](actions/search-austrian-streets.md)
- [Search German Localities](actions/search-german-localities.md)
- [Search German Streets](actions/search-german-streets.md)
- [Search Liechtenstein Localities](actions/search-liechtenstein-localities.md)
- [Search Liechtenstein Streets](actions/search-liechtenstein-streets.md)
- [Search Swiss Localities](actions/search-swiss-localities.md)
- [Search Swiss Streets](actions/search-swiss-streets.md)
