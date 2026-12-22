# EONET: List Magnitudes

Retrieves magnitudes from EONET.

```
POST https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-magnitudes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EONET `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-magnitudes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-magnitudes/run', {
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
      "description": "string",
      "id": "string",
      "link": "https://example.com",
      "name": "Ava Chen",
      "unit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | string |  |
| `link` | string |  |
| `name` | string |  |
| `unit` | string |  |

## Native endpoint

Through the native EONET API, this operation is `GET /magnitudes` (base URL `https://eonet.gsfc.nasa.gov/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-magnitudes.md) for the provider-specific parameters and requirements.

