# Crawlbase: Get Storage Total Count

Retrieves the total storage item count from Crawlbase.

```
POST https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-storage-total-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crawlbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-storage-total-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-storage-total-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `totalCount` | number | Total number of documents in Crawlbase storage. |

## Native endpoint

Through the native Crawlbase API, this operation is `GET /storage/total_count` (base URL `https://api.crawlbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-storage-total-count.md) for the provider-specific parameters and requirements.

