# Crawlbase: Get Storage Item

Retrieves a stored page from Crawlbase.

```
POST https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-storage-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crawlbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-storage-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-storage-item/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rid` | string | no | Request identifier for the stored item. Provide either RID or URL. Example: `RID`. |
| `url` | string | no | Crawled URL for the stored item. Provide either URL or RID. Example: `https://example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "original_status": 1,
      "pc_status": 1,
      "rid": "string",
      "stored_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string | Stored response body. |
| `original_status` | number | Original HTTP status. |
| `pc_status` | number | Crawlbase processing status. |
| `rid` | string | Storage request ID. |
| `stored_at` | date | Storage timestamp. |
| `url` | string | Stored URL. |

## Native endpoint

Through the native Crawlbase API, this operation is `GET /storage` (base URL `https://api.crawlbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-storage-item.md) for the provider-specific parameters and requirements.

