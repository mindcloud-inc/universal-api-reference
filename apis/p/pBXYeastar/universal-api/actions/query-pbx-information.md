# PBX Yeastar: Query PBX Information

Retrieves PBX information from PBX Yeastar.

```
POST https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/query-pbx-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PBX Yeastar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/query-pbx-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/query-pbx-information/run', {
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
      "data": {},
      "errcode": 1,
      "errmsg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | PBX information. |
| `errcode` | number | Yeastar result code. 0 means success. |
| `errmsg` | string | Yeastar result message. |

## Native endpoint

Through the native PBX Yeastar API, this operation is `GET /system/information` (base URL `{{credentials.baseUrl}}/openapi/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-pbx-information.md) for the provider-specific parameters and requirements.

