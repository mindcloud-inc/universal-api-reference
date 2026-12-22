# Inoreader: List Stream Item IDs

Retrieves item IDs from an Inoreader stream.

```
POST https://connect.mindcloud.co/v2/universal/apps/inoreader/actions/list-stream-item-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Inoreader `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inoreader/actions/list-stream-item-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "streamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inoreader/actions/list-stream-item-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "streamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `streamId` | string | yes | Stream ID to fetch item IDs from. |
| `maxItems` | number | no | Number of item IDs to return. |
| `order` | string | no | Return newest first by default, or oldest first with o. |
| `startTime` | number | no | Unix timestamp from which to begin fetching item IDs. |
| `excludeTarget` | string | no | Exclude a target stream or state such as the read state. |
| `includeTarget` | string | no | Include only item IDs matching a specific target label or state. |
| `continuation` | string | no | Continuation token from a previous response. |
| `includeAllDirectStreamIds` | boolean | no | Include automatically added folder tags in direct stream IDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "continuation": "string",
      "direction": "string",
      "itemRefs": [
        {}
      ],
      "items": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `continuation` | string | Continuation token for the next page when more item IDs are available. |
| `direction` | string | Detected text direction if present in the response. |
| `itemRefs` | array<object> | Article ID references with direct stream IDs and timestamps. |
| `items` | array<object> | Lightweight list placeholder returned by the endpoint. |

## Native endpoint

Through the native Inoreader API, this operation is `GET /stream/items/ids` (base URL `https://www.inoreader.com/reader/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stream-item-ids.md) for the provider-specific parameters and requirements.

