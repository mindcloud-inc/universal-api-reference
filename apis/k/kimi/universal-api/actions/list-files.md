# Kimi: List Files

Retrieves your uploaded files from Kimi.

```
POST https://connect.mindcloud.co/v2/universal/apps/kimi/actions/list-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kimi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kimi/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kimi/actions/list-files/run', {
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
      "bytes": 1,
      "createdAt": 1,
      "filename": "Ava Chen",
      "id": "string",
      "object": "string",
      "purpose": "string",
      "status": "string",
      "statusDetails": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bytes` | number | File size in bytes. |
| `createdAt` | number | Creation timestamp. |
| `filename` | string | Original file name. |
| `id` | string | File identifier. |
| `object` | string | Object type. |
| `purpose` | string | Upload purpose. |
| `status` | string | Processing status. |
| `statusDetails` | string | Additional status details. |

## Native endpoint

Through the native Kimi API, this operation is `GET /v1/files` (base URL `https://api.moonshot.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-files.md) for the provider-specific parameters and requirements.

