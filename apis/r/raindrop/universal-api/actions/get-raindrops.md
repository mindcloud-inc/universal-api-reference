# Raindrop: Get Raindrops



```
POST https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-raindrops/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raindrop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-raindrops/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-raindrops/run', {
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
| `collectionId` | string | no | Collection ID. Use 0 for all raindrops except Trash. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "_id": 1,
          "collection": {
            "$id": 1
          },
          "cover": "string",
          "created": "string",
          "domain": "string",
          "excerpt": "string",
          "lastUpdate": "string",
          "link": "https://example.com",
          "note": "string",
          "tags": [
            "string"
          ],
          "title": "string",
          "type": "string"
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
| `items` | array<object> |  |
| `items[]._id` | number |  |
| `items[].collection.$id` | number |  |
| `items[].cover` | string |  |
| `items[].created` | string |  |
| `items[].domain` | string |  |
| `items[].excerpt` | string |  |
| `items[].lastUpdate` | string |  |
| `items[].link` | string |  |
| `items[].note` | string |  |
| `items[].tags` | array<string> |  |
| `items[].title` | string |  |
| `items[].type` | string |  |
| `result` | boolean |  |

## Native endpoint

Through the native Raindrop API, this operation is `GET /raindrops/:collectionId` (base URL `https://api.raindrop.io/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-raindrops.md) for the provider-specific parameters and requirements.

