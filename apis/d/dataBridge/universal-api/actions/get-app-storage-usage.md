# DataBridge: Get App Storage Usage

Retrieves app storage usage from DataBridge.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/get-app-storage-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataBridge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/get-app-storage-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/get-app-storage-usage/run', {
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
      "appId": "string",
      "chunkRawBytesMb": 1,
      "docRawBytesMb": 1,
      "documentCount": 1,
      "multivectorMb": 1,
      "totalMb": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `chunkRawBytesMb` | number |  |
| `docRawBytesMb` | number |  |
| `documentCount` | number |  |
| `multivectorMb` | number |  |
| `totalMb` | number |  |

## Native endpoint

Through the native DataBridge API, this operation is `GET /usage/app-storage` (base URL `https://api.morphik.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-storage-usage.md) for the provider-specific parameters and requirements.

