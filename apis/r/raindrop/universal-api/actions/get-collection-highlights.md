# Raindrop: Get Collection Highlights



```
POST https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-collection-highlights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raindrop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-collection-highlights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-collection-highlights/run', {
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
| `collectionId` | string | no | Collection ID to list highlights from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "items": [
        {
          "_id": "string",
          "color": "string",
          "created": "string",
          "link": "https://example.com",
          "note": "string",
          "raindropRef": 1,
          "tags": [
            "string"
          ],
          "text": "string",
          "title": "string"
        }
      ],
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `items` | array<object> |  |
| `items[]._id` | string |  |
| `items[].color` | string |  |
| `items[].created` | string |  |
| `items[].link` | string |  |
| `items[].note` | string |  |
| `items[].raindropRef` | number |  |
| `items[].tags` | array<string> |  |
| `items[].text` | string |  |
| `items[].title` | string |  |
| `result` | boolean |  |

## Native endpoint

Through the native Raindrop API, this operation is `GET /highlights/:collectionId` (base URL `https://api.raindrop.io/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-collection-highlights.md) for the provider-specific parameters and requirements.

