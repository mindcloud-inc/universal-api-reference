# Crawlbase: Fetch Storage Bulk Items

Retrieves stored pages in bulk from Crawlbase.

```
POST https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/fetch-storage-bulk-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crawlbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/fetch-storage-bulk-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rids": "RID1,RID2,RID3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/fetch-storage-bulk-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rids": "RID1,RID2,RID3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rids` | string<string> | yes | Array of storage RIDs to retrieve. Crawlbase processes a maximum of 100 RIDs per request. Accepts multiple values as an array. Example: `RID1,RID2,RID3`. |
| `autoDelete` | boolean | no | Whether Crawlbase should delete fetched storage items after retrieval. Defaults to false. Default: `false`. |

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
| `body` | string | Base64 encoded and gzip compressed stored content. |
| `original_status` | number | Original HTTP status. |
| `pc_status` | number | Crawlbase processing status. |
| `rid` | string | Storage request ID. |
| `stored_at` | date | Storage timestamp. |
| `url` | string | Stored URL. |

## Native endpoint

Through the native Crawlbase API, this operation is `POST /storage/bulk` (base URL `https://api.crawlbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-storage-bulk-items.md) for the provider-specific parameters and requirements.

