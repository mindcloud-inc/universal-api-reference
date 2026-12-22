# Bluebarry: List Live Product Feeds

Retrieves live product feeds from Bluebarry.

```
POST https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/list-live-product-feeds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bluebarry `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/list-live-product-feeds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/list-live-product-feeds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "clonedFrom": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "creatorId": "string",
      "id": "string",
      "lastSyncDate": "2026-05-07T12:00:00.000Z",
      "lastSyncErrorMessage": "string",
      "lastSyncStatus": "string",
      "mappingRules": [
        {}
      ],
      "modifiedDate": "2026-05-07T12:00:00.000Z",
      "modifierId": "string",
      "name": "Ava Chen",
      "productFeedIdentifierColumn": "string",
      "reference": "string",
      "tenant": "string",
      "tenantId": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clonedFrom` | string |  |
| `createdDate` | date |  |
| `creatorId` | string |  |
| `id` | string |  |
| `lastSyncDate` | date |  |
| `lastSyncErrorMessage` | string |  |
| `lastSyncStatus` | string |  |
| `mappingRules` | array<object> |  |
| `modifiedDate` | date |  |
| `modifierId` | string |  |
| `name` | string |  |
| `productFeedIdentifierColumn` | string |  |
| `reference` | string |  |
| `tenant` | string |  |
| `tenantId` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Bluebarry API, this operation is `GET /data/LiveProductFeeds` (base URL `https://data.bluebarry.ai/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-live-product-feeds.md) for the provider-specific parameters and requirements.

