# Braintrust: List Organizations

Retrieves organizations from Braintrust.

```
POST https://connect.mindcloud.co/v2/universal/apps/braintrust/actions/list-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Braintrust `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/braintrust/actions/list-organizations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/braintrust/actions/list-organizations/run', {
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
      "apiUrl": {},
      "created": "string",
      "id": "string",
      "imageRenderingMode": {},
      "isDataplanePrivate": {},
      "isUniversalApi": {},
      "name": "Ava Chen",
      "proxyUrl": {},
      "realtimeUrl": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiUrl` | object |  |
| `created` | string |  |
| `id` | string |  |
| `imageRenderingMode` | object |  |
| `isDataplanePrivate` | object |  |
| `isUniversalApi` | object |  |
| `name` | string |  |
| `proxyUrl` | object |  |
| `realtimeUrl` | object |  |

## Native endpoint

Through the native Braintrust API, this operation is `GET /v1/organization` (base URL `https://api.braintrust.dev`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-organizations.md) for the provider-specific parameters and requirements.

