# Tophhie Cloud: Check IP



```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/check-ip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/check-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/check-ip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | The IP address to query. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reverseCheck` | boolean | no | Whether to perform a reverse DNS lookup on the IP address. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ipVersion": 1,
      "mapsUrl": {},
      "metadata": {},
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ipVersion` | number | Detected IP version. |
| `mapsUrl` | object | Map links for the IP location. |
| `metadata` | object | Provider metadata for the IP lookup. |
| `result` | string | Queried IP address or location result. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /IPCheck` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-ip.md) for the provider-specific parameters and requirements.

