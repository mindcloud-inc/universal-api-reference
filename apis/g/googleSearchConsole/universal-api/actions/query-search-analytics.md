# Google Search Console: Query Search Analytics



```
POST https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/query-search-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Search Console `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/query-search-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteUrl": "https://example.com",
    "startDate": "YYYY-MM-DD",
    "endDate": "YYYY-MM-DD"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/query-search-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteUrl": "https://example.com",
      "startDate": "YYYY-MM-DD",
      "endDate": "YYYY-MM-DD"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteUrl` | list<string> | yes | The Search Console property URL to query, such as a URL-prefix property or a sc-domain property. |
| `startDate` | date | yes | Start date of the requested date range in YYYY-MM-DD format, in Pacific Time. Example: `YYYY-MM-DD`. |
| `endDate` | date | yes | End date of the requested date range in YYYY-MM-DD format, in Pacific Time. Example: `YYYY-MM-DD`. |
| `dimensions[]` | array<string> | no | Optional list of dimensions to group rows by, such as country, device, page, query, date, or hour. |
| `type` | list<string> | no | Optional search result type filter. Docs list web, image, video, news, googleNews, and discover. One of: `discover`, `googleNews`, `image`, `news`, `video`, `web`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dimensionFilterGroups[]` | array<object> | no | Optional dimension filter groups payload matching the Search Analytics API request body format. |
| `aggregationType` | list<string> | no | Optional aggregation type. Docs list auto, byPage, byProperty, and byNewsShowcasePanel with scope restrictions. One of: `auto`, `byNewsShowcasePanel`, `byPage`, `byProperty`. |
| `dataState` | list<string> | no | Optional data freshness mode. Docs list final, all, and hourly_all. One of: `all`, `final`, `hourly_all`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicks": 1,
      "ctr": 1,
      "impressions": 1,
      "keys": [
        "string"
      ],
      "position": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicks` | number | Number of clicks the property received for this row. |
| `ctr` | number | Click-through rate, calculated as clicks divided by impressions. |
| `impressions` | number | Number of times the property appeared in search results for this row. |
| `keys` | array<string> | Dimension values that identify this row, in the order the dimensions were requested. |
| `position` | number | Average position of the property in search results for this row. |

## Native endpoint

Through the native Google Search Console API, this operation is `POST sites/:siteUrl/searchAnalytics/query` (base URL `https://www.googleapis.com/webmasters/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/query-search-analytics.md) for the provider-specific parameters and requirements.

