# Nango: Update Connection Metadata Bulk (Deprecated)



```
POST https://connect.mindcloud.co/v2/universal/apps/nango/actions/update-connection-metadata-bulk-deprecated/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nango `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nango/actions/update-connection-metadata-bulk-deprecated/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nango/actions/update-connection-metadata-bulk-deprecated/run', {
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
      "connectionId": "string",
      "metadata": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectionId` | string |  |
| `metadata` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native Nango API, this operation is `PATCH /connection/metadata` (base URL `https://api.nango.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-connection-metadata-bulk-deprecated.md) for the provider-specific parameters and requirements.

