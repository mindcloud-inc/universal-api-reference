# Erase.bg: Get Current Usage

Retrieves current usage details from Erase.bg.

```
POST https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-current-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Erase.bg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-current-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-current-usage/run', {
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
      "credits": {
        "total": 1,
        "used": 1
      },
      "storage": {
        "total": 1,
        "used": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | object |  |
| `credits.total` | number |  |
| `credits.used` | number |  |
| `storage` | object |  |
| `storage.total` | number |  |
| `storage.used` | number |  |

## Native endpoint

Through the native Erase.bg API, this operation is `GET /service/platform/payment/v1.0/usage` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-usage.md) for the provider-specific parameters and requirements.

