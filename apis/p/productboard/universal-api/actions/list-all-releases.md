# Productboard: List All Releases

Retrieves releases from your Productboard workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/productboard/actions/list-all-releases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productboard/actions/list-all-releases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productboard/actions/list-all-releases/run', {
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
      "archived": true,
      "description": "string",
      "id": "string",
      "links": {},
      "name": "Ava Chen",
      "releaseGroup": {},
      "state": "string",
      "timeframe": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `links` | object |  |
| `name` | string |  |
| `releaseGroup` | object |  |
| `state` | string |  |
| `timeframe` | object |  |

## Native endpoint

Through the native Productboard API, this operation is `GET /releases` (base URL `https://api.productboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-releases.md) for the provider-specific parameters and requirements.

